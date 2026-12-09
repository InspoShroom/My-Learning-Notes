## 实验要求

大致如下，详细需阅读开发文档：

- 实验环境：Linux或者使用docker；
- 实验说明不必到场，验收到场即可；



## lab0

标题：GDB & QEMU 调试64位RISC-V LINUX

内容：

1. 使用交叉编译工具，完成linux内核代码编译；
2. 使用QEMU运行内核；
3. 熟悉GDB和QEMU联合测试；

### 实验理解

1. **什么是交叉编译**

	**交叉编译，cross compilation**：指在一个平台编译生成另一个平台可以执行的文件。其中前者叫做宿主机（host），后者叫做目标机（target）

	举个例子：在windows x86-64上运行gcc，其本身就是一个x86-64程序，所以可以运行在主机上，同时编译生成的二进制文件也是x86-64机器码，可以直接在本地跑；而在实验中，我们使用的 riscv64-linux-gnu-gcc 是一个x86-64可执行程序，但是编译的结果是riscv的机器码，所以必须得跑到像QEMU这样的虚拟机，或者真实的RISC-V开发板上。

	交叉编译通常指的也不是单个的编译器，而是交叉工具链（toolchain），包含了编译器gcc、连接器ld、反汇编器objdump、二进制转换工具objcopy 等。

2. **为什么要用交叉编译**

	对于实验本身来讲，这牵扯到一个先后顺序问题。因为我们的目标是从零构建出一个完整的操作系统，所以目标机器此时甚至没有编译器和操作系统，自然只能通过宿主机交叉编译出内核镜像再加载运行。

	如果抛开实验本身，也可能是因为没有目标硬件，或者目标的算力太差。一些嵌入式设备、开发版都存在内存小、cpu慢的问题，直接让它们编译Linux内核时间很长甚至可能内存溢出，所以用交叉编译可以提高效率；

3. **什么是QEMU**

	**QEMU（Quick Emulator）**是一个开源的硬件模拟器。它能够虚拟出一整台完整的目标计算机：不只是 CPU，还包括内存、磁盘、串口、中断控制器等一整套硬件。

	QEMU是用纯软件去模拟整机硬件和指令集的（程序性虚拟，不借用/占用物理CPU），与Docker、VMware有一定的区别，对于跨架构跑内核，QEMU最适合不过。

	我在windows上进行实验，整个环境层级大致是这样的：

	1. 最底层，是我的windows系统、x86-64 CPU架构，最终所有的计算都运行在这一层；
	2. 往上，我使用了WSL2来模拟Linux环境。因为ubuntu和windows使用的cpu架构都是x86-64。所以WSL只需要用到cpu的硬件虚拟化，还是跑在实际的核心上，windows之负责性能调度和管理；
	3. Ubuntu上运行QEMU，整个QEMU就是一个没装操作系统的RISC-V裸机硬件，所以需要我们填充内核；
	4. 在Lab0中，我们是交叉编译了Linux内核并让QEMU运行；在后续的实验中，我们换用了自己编写的RISC-V核，并逐步扩展实现相关功能；

	总之就是几层映射关系，一步一步推导理解即可。

	在真实的物理机上，我们无法在操作系统之上写调试去调它自己，使用QEMU和GDB就是从其中脱离出来，站在WSL的一个全局视角去管理。QEMU可以随时暂停虚拟CPU的执行，将状态传递给GDB，这样就可以像普通的程序一样进行相关调试了。

4. **关于操作系统**

	可以用几句话大致概括操作系统：

	1. 操作系统就是一个程序，并且是一个死循环；

		> 1. 为什么必须是死循环?
		>
		> 	因为操作系统本身是物理硬件的最后一道防线，普通程序可以return 0退出，将控制权还给操作系统。但是OS不能随意退出，这可能会导致CPU失去指令指针，从而使得计算机死机
		>
		> 2. 具体如何驱动?
		>
		> 	平时休眠，靠时钟中断，键盘网卡等硬件中断，以及用户程序的系统调用等来唤醒它
		>
		> 3. 为什么需要用中断来驱动，不能顺序执行吗?
		>
		> 	首先，因为CPU的速度是ns级，而外设速度是ms级，二者速度相差巨大
		>
		> 	其次，如果没有中断，CPU需要执行轮询(Polling)，这会导致CPU大部分时间都在进行询问和检查，算力被浪费.
		>
		> 	当有了中断，CPU空闲时直接进入idle状态。如果正在做其他计算，在收到一个中断后，它会停止当前任务，转头先处理新任务，然后再回去接着执行

	2. 操作系统**内核**一般都是由C语言加上汇编语言编写的，最终通过汇编和链接得到可执行的机器码；例如：Linux系统是由绝大部分的C语言加上部分汇编语言写成的。

		这里专门说“内核”，是因为一个完整的操作系统一般认为是由操作系统内核和和用户态系统软件（shell、系统库、基础工具、图形界面）组成的，后者是运行在用户态的。

	3. 操作系统和用户程序的区别就是特权阶级不同（理论课有详细描述）

5. **内核镜像是什么**

	**镜像（Image）**，这里的镜像，指的是剥离了调试内容，符号名，端头部表，测试元数据等的纯粹二进制机器码其体积更小，专门喂给CPU/QEMU硬件执行，比如实验中的文件：Image。实验中的vmlinux则是标准的ELF格式文件，保留了上述提到的内容，主要用来喂给GDB调试器。

	Kernel镜像，即纯净CPU指令流二进制块：Image；

	磁盘根文件系统镜像，即硬盘扇区的镜像：rootfs.img；

6. **Shell和Ternimal的理解**

	Shell和Terminal是两个完全不同的东西，但是二者的本质都是程序，其中Terminal是一个GUI程序，而Shell是一个CLI命令行程序：

	- Terminal/终端的作用是：申请一个窗口，绘制文字像素，以及监听鼠标和键盘事件; 

	- Shell则是用于接收终端传过来的字符，并解析其中的含义，再调动kernel去执行具体操作，并将最终得到的结果返回。

	在计算机发展初期，终端是一个独立的机器，它通过电缆和计算机连接。程序员通过终端向计算机发送命令和请求，计算机处理后将结果返回终端，终端再进行处理，并将结果绘制到显示屏上。而"终端"这个名称也很好理解，它就相当于计算机系统的末端，并在此与人进行交互.

	另外，对于Shell，也有两种角度去理解它在计算机系统中的定位:

	- 如果对于狭义的操作系统，那么就特指内核kernel，那么Shell则是运行在kernel上方的一个普通的用户态程序。
	- 如果对于广义的操作系统，即我们熟悉的全家桶。那么Shell则是跟随发布的一个基础组件

	但不论怎么讲，如果从层级来看，Shell就是夹在人/终端和kernel之间的一个解释器，充分发挥着"壳"的作用.

7. **硬件的大致分类:**

	- 主机核心：CPU，内存条(RAM)，主板芯片组以及总线

	- 主机控制与存储：硬盘，显卡，各种控制芯片(USB主控芯片，声卡芯片，网卡芯片等)

	- 外设：

		1. 输入：键盘，鼠标，摄像头，麦克风，触摸板; 
		2. 输出：显示器屏幕，扬声器; 
		3. 物理接口：USB，HDMI，音频3.5mm孔，type-c口等

8. **什么是固件**

	用一句话总结：**固件的本质是一个二进制程序，编译后生成机器指令集。又因为代码需要有物理载体，固件代码就是通过物理芯片中的成千上万个特殊的晶体管开关状态给包装起来的.** 

	一个简单的对比：

	- 硬件：看得见摸得着的物理电路;

	- 软件：保存在电脑上的可以安装和卸载的高级应用
	- 固件："固化"在硬件芯片里的软件 .

	它一般被直接烧录(Flash)在主板或设备的非易失性存储芯片(如 EEPROM / SPI Flash ROM)中。计算机刚刚通电的一瞬间，内存(RAM)里是空的，硬盘还没被读取，CPU 也什么都不知道。这时候最先跑起来的就是固件，它主要做下面的一些事：

	- 硬件检查(POST，上电自检)：检查 CPU 针脚是否正常、主板供电是否稳定、插了几根内存条、显卡是否点亮。
	- 初始化最基础的芯片配置：把内存控制器配置好，让 RAM 能存取数据；初始化简单的串口或屏幕输出。
	- 寻找并加载操作系统(Bootloader 职责)：固件去硬盘或网络上寻找操作系统的内核镜像，把内核拷贝到内存中，然后把 CPU 控制权交接(Jump)给内核，固件的大部分初天使命就完成了。

	常见的固件有：

	- PC 电脑上的：经典的 **BIOS**(Basic Input/Output System)以及现代的 **UEFI**。
	- 路由器/嵌入式设备上的：U-Boot。
	- 外设里面的：你的鼠标、键盘、固态硬盘(SSD 控制器)、显卡里面其实都运行着各自专属的固件微代码。
	- 实验中的例子：OpenSBI(Open Source Supervisor Binary Interface)。

	在 RISC-V 架构下，计算机一开机运行在最高权限的 **M-mode(机器模式)**，运行的就是 OpenSBI 固件。它负责把底层硬件垫平，然后降权到 S-mode 启动 Linux 内核。

	> 至于为什么不将这一部分代码放入到硬盘，这就牵扯到了先有鸡还是先有蛋的问题：
	>
	> 1. 现代的硬盘的通信协议很复杂，需要硬盘主控芯片，文件系统驱动才能读出里面的文件；
	> 2. 所以要想读取硬盘中的操作系统代码，首先需要读取硬盘驱动代码，但是电脑刚启动时，内存是空的，所以也没有办法读取代码；而如果直接将驱动代码放入硬盘，那么就会陷入死锁。
	> 3. 只有一个电路极其简单，接通电源就能直接读出字节的芯片才能够破局，只要一通电，CPU无条件地从小芯片连接的物理地址抓取第一条指令；而这个芯片中的代码负责点亮内存，初始化总线，加载驱动，最终解开硬盘，成功唤醒操作系统
	>
	> 这也是为什么启动系统叫做“Bootstrap”(拔着自己的鞋把自己提起来)

9. **什么是内核 kernel**

	​	平时我们嘴里常说的“操作系统”(如 Ubuntu Linux、Windows 11、macOS)，实际上是一个庞大的全家桶(包含了图形桌面、终端命令、各种系统工具)。但操作系统的核心灵魂只有一个，就是内核(Linux 内核、Windows NT 内核、XNU 内核)。

10. **什么是核显?**

	核显(integrated Graphics / iGPU) 。在CPU芯片内部的一块图形计算单元。而独显是主板上独立的一大块芯片，它的性能更强大，同时功耗也更大。平时静音省电时，一般都是核显在工作.

11. **什么是OpenSBI**

	SBI：supervisor binary interface，指的是运行在S态的操作系统内核如果通过ecall向运行在M态的底层固件（比如OpenSBI）申请服务的**接口规范**。

	而OpenSBI是一套固件软件，也就是根据上面提到的接口规范做出的一个固件程序

12. **什么是Bootloader**

	可以翻译为：引导加载程序。本质是一个固件程序



### 实验过程

1. 搭建环境，安装交叉toolchain、构建程序的软件包，以及qemu模拟器、GDB调试器
2. 获取Linux源码，以及根文件系统镜像rootfs.img，可以粗略理解为前面提到的用户态程序，这里更准确地说是一个虚拟硬盘，里面包含了基础的目录，比如：/bin（基础命令）、/sbin（系统管理程序）等，即根文件系统；
3. 编译Linux内核，得到vmlinux；
4. 用QEMU运行内核；
5. 学会使用GDB进行内核调试；



插件：

- GDB Dashboard的状态理解:

    `Assembly`：**反汇编结果**。显示当前程序计数器PC正在执行的RISC-V汇编指令

    `Breakpoints`：**断点监控列表**。显示我当前设置了哪些断点，以及对应的位置，被触发的次数

    `Expressions`：自定义监视器。类似 IDE 中的 Watch 窗口，用来追踪自定义表达式。

    `History`：命令历史。记录最近瞧过的调试命令

    `Memory`：内存透视面板。可用来指定监控某一块内存地址或栈顶内存。比如：`dashboard memory watch $sp 32`：即当前栈顶sp村的32字节内容

    `Registers`：**寄存器**。列出32个通用寄存器中的十六进制数值

    `Source`：C语言源代码。当拥有完整调试行号时，此处会显示对应的C文件源码

    `Stack`：**函数调用栈帧**。显示当前函数是由谁调用的，或者是从哪层函数跳进来的。其中数字越大的对应外层，数字0对应的是栈顶

    `Threads`：**线程**。显示正在调试的式哪一个物理核心(RISC-V称为Hart)

    `Variables`：局部变量。打印当前C函数内部的局部变量以及取值

    更加详细的一些描述:






## Lab1

### 实验理解

1. RISC-V 相关内容

	- 指令集内容
	- 三种特权模式：U、S、M
	- 

	





#### 扩展内联汇编

即：**GCC Extended Asm**

`spec`：specification 规范标准



1. 什么是内联汇编

	通过关键字引入提供将汇编语言源代码嵌入C程序的能力。

	但是标准C中是没有asm这个关键字的，所以**内联汇编说到底是编译器的扩展**，而不是C语言本身的语法。GCC和Clang都提供了这个扩展，并且语法通用。MSVC在32位下也有支持，但是要粗略的多，并且和前二者语法不匹配，到了x64直接不支持内联汇编了。

2. 理解sbi.c文件

	头文件中写的结构体，只是一个容器，用来将值装成C语言能够返回的东西；真正的核心是里面的内联汇编。

	<img src="./assets/About_Lab/sbi_header.png" alt="sbi.h struct sbiret and SBI function declarations" style="zoom:50%;" />

	要分清，sbi.h文件中最开始的struct是**结构体**，而后面的都是返回结构体的**函数！**

	mv 是伪指令，即move。汇编器展开成：addi 目标，源，0；即将源寄存器的值抄到目标寄存器

ecall，从S态切换到M态

走完这八条，寄存器里的情况是：a7 里是 0x4442434e，a6 里是 0x2，a0 里是 0x30。

然后执行 ecall。CPU 进 M 态，OpenSBI 一看 a7 是 0x4442434e，知道你要用 Debug Console；再看 a6 是 0x2，知道你要写一个字节；于是把 a0 里的 0x30 送到串口。终端收到 0x30，按 ASCII 显示成字符 0。

不同的函数对应的功能不同，像sbi_debug_console_write_byte只写一个字节，后续的参数补0即可



1. 使用冒号来分隔汇编模板后面的各个操作数段；

语法的两种形式，第一种是四段：

```assembly
__asm__ 限定符(
	汇编指令
	:输出操作数
	[:输入操作数
	[:破坏描述]])
	
比如:

   __asm__ volatile (
        "instruction1\n"
        "instruction2\n"
        ......
        ......
        "instruction3\n"
        ：[out1] "=r" (v1),[out2] "=r" (v2)
        ：[in1] "r" (v1)，[in2] "r" (v2)
        ："memory"
    );
```



所谓破坏描述，指的就是：这段汇编会在执行过程中将某些寄存器或者内存的内容覆盖掉，原来的值不再可信

第二种多一段，末尾加`:跳转标签`，这是asm goto用的，让一段汇编跳到C代码的某个标签；

“r”：是约束。表示操作数必须放在一个通用寄存器里。

“=”：是修饰符，不是约束。表示只写。

只有一个r的时候，方向由它的位置决定，出现在输入段就是只读，出现在输出段并且没有修饰符的情况下默认也是只写，不过一般都习惯写上=



**三个限定符**

- `volatile`

    通常扩展汇编是用来做输入输出的计算的，但是语句也可能有副作用，这时需要用`volatile`关掉一些优化，防止编译器把它删掉或者挪用位置。

- `inline`

    用来告诉编译器这段汇编足够小，为了内联可以按最小尺寸计算。实际项目里很少用。

- `goto`

     只配合 asm goto 使用，声明这段汇编可能跳到后面列出的标签之一。



spec：specification，规范，也即官方发布的正式标准文档。

四份手册文档的内容：

- Assembly Programmer's Manual 里主要是寄存器 ABI 命名、调用约定、CSR 编号表和重定位（%hi、%lo、%pcrel_hi 这些）；
- RISC-V Unprivileged Spec 是非特权指令集规范。它定义所有不带特权概念的指令，包括基础整数指令集、乘除扩展、原子扩展、浮点扩展、压缩指令，以及指令编码格式。它还定义了 csrrw、csrrs 这些访问 CSR 的指令本身，但不定义每个 CSR 里有什么位。
- RISC-V Privileged Spec 是特权级规范。它定义 M、S、U 三种模式怎么切换、trap 怎么发生怎么返回、每个 CSR 的位域含义，以及虚拟内存和页表格式。你 lab1 后半段用到的 sstatus、sie、stvec、scause、sepc，还有后面页表实验的 satp，全部以这份为准。我前面说 SIE 是 bit 1、STIE 是 bit 5，出处就是这里。
- RISC-V SBI Specification 是 S 态二进制接口规范。它定义内核在 S 态怎么通过 ecall 请求 M 态固件服务，包括每个功能的 EID 和 FID、参数放哪个寄存器、返回值怎么解释。你的 sbi_ecall 和那几个常量 0x4442434e、0x53525354、0x54494d45 都出自这份。



1. 目录架构:

``` text
├── arch
│   └── riscv
│       ├── include
│       │   ├── defs.h
│       │   └── sbi.h
│       ├── kernel
│       │   ├── head.S
│       │   ├── Makefile
│       │   ├── sbi.c
│       │   └── vmlinux.lds
│       └── Makefile
├── include
│   ├── printk.h
│   ├── stddef.h
│   └── stdint.h
├── init
│   ├── main.c
│   ├── Makefile
│   └── test.c
├── lib
│   ├── Makefile
│   └── printk.c
└── Makefile
```



1. arch，放和架构相关的内容

    其中include的两个文件，前者是CSR（Control and Status Register 控制状态寄存器）的宏，后者是OpenSBI接口用的声明；

    kernel里面是内核本体，head.S是汇编入口，sbi.c封装ecall，vmlinux.lds是链接脚本，Makefile负责自动化编译；

    高一层的Makefile，用来链接vmlinux、抽出Image等

2. include，通用头文件

    printk.h 声明格式化输出函数

    后两个都是自己写的类型定义

3. init，内核的C入口

    start_kernel以及test

4. lib，库函数

    只有printk.c的实现





2. head.S 文件

    ​	**内核第一条指令所在的地方**。QEMU加载完镜像，OpenSBI初始化硬件后，跳到0x80200000，执行的第一段代码就在这里

    ​	为什么要用汇编？

    ​	A：C函数一开头要用栈。编译器给每个函数生成的序言里第一步通常是调整 sp，函数里的局部变量、保存的返回地址全在栈上。而在设置 sp 之前，sp 是 OpenSBI 留下的残留值，根本没有合法的栈可指向。

    ​	boot_stack 标记这块区域的起点，.space 占出实际字节数，boot_stack_top 标记终点。链接脚本里 .bss 段的第一个收集项就是 `*(.bss.stack)`，所以这块栈会落在 .bss 的最开头。XYZ是占位符，要换成实际大小

    ​	la 是加载地址的伪指令，它会被汇编器展开成一对 auipc 加 addi，相对于当前指令的位置算出 boot_stack_top 的绝对地址。这里不能用 li，li 是加载立即数的，只能处理常数，而 boot_stack_top 的地址要等链接器把所有段摆好才知道，是个链接期才确定的值。用 li 会报重定位错误。

    ​	把地址装进 sp，栈就建好了。

    ​	用栈顶而不是栈底，因为栈向低地址方向增长，push 相当于 sp 减。sp 指向栈顶，往下用才是空的地方，指到栈底的话第一条 push 就写到栈外面去了。

    ​	call 是调用伪指令，展开成 auipc 加 jalr，同时把下一条指令的地址存进 ra。用 j 也能跳过去，但那不叫调用。start_kernel 是 C 函数，编译器按被调用的约定生成它，用 call 更规范。虽然它实际上永远不会返回。



3. sbi.c

    ​	SBI调用的封装层。内核跑在S态，但是输出字符，设置定时器这些事只能由M态的OpenSBI做，S态的唯一通路就是ecall指令。这个文件就是将这条通路包成几个好用的函数

    `sbi_set_timer`：EID 0x54494d45 表示 TIME 扩展，FID 是 0 表示这个扩展里的设置定时器功能，arg0 是 stime_value 也就是下一次中断的目标时刻。

    **sbi_debug_console_write_byte**：传的是：EID 表示 Debug Console 扩展，FID 是 2 表示写单个字节，arg0 是要写出去的那个字节。



4. defs.h

    ​	({})是GNU的语句表达时扩展，**不是标准C的语法，是GCC的**，作用是将一段代码块当成一个值来用，块中最后一句的值就是表达式的值，最后的__v决定了csr_read(...)返回了什么。

    ​	uint64_t __v：临时变量

    ​	`"csrr %0，" #csr` 是指令模板。csrr 是读 CSR 的伪指令。%0 是占位符，对应后面第一个操作数。#csr 是字符串化，把宏参数直接变成字符串。所以 csr_read(sstatus) 展开后就是 `csrr %0，sstatus`。

    ​	`"=r"(__v)` 是输出段，让编译器挑个寄存器接住读出来的值，过后写回 __v。

    ​	中间那个冒号之间是空的，因为读 CSR 不需要输入操作数。

    ​	`"memory"` 放在破坏描述里，防止编译器把这段汇编前后的访存顺序重排。



- 时钟中断处理

1. 改vmlinux.lds以及head.S

    **lds是链接脚本**，供连接器ld使用，通过-T参数传进去，用来指定每个段摆在哪个地址，怎么摆。

    head.S属于启动流程，OpenSBI跳过来后立刻执行

    entry.S里面的_traps是trap的入口，

    ​	先说清楚为什么的段名要改。原来的 head.S 在 .text.entry 段，链接脚本把它排在第一个，所以 _start 正好在 0x80200000。现在 _traps 要用 .text.entry，head.S 就得让位，搬到 .text.init 去，同时链接脚本要把 .text.init 排到 .text.entry 前面

    ​	顺序就是地址顺序。先 .text.init 再 .text.entry，_start 才在 0x80200000，_traps 紧随其后。

    **四个初始化**

    ​        trap，即陷阱，指的是：**CPU被打断，跳到别处执行，处理完再回来**的过程

    ​        首先第一行把entry.S中定义的 _traps 地址装进t0，第二行将它写进stvec，stvec的低两位是模式位，内部写的是函数真实地址，低两位天然为0，所以是Direct模式，**意思是所有的trap一律跳到 _traps**。

    ​        第一行t0赋1，第二行左移5位，得到0x20，即一个只有bit5是1的掩码；第三行 csrs 表示按**掩码置位**，效果是将sie的 bit 5变为1，其他位不变。**sie是“允许哪些类型的中断”**，**其中的bit 5叫SITE，supervisor timer interrupt enable，专门控制S态时钟中断**，置1相当于打开开关，允许这个中断

    ​        第一行将time寄存器的值读进a0，time是mtime的影子。第二行t-赋值10000000，对于10MHz时钟的一秒，第三行算出a0 =  现在+1秒；第四行call是调用函数，参数在a0里传，函数内部又走了sbi_ecall，最终由OpenSBI把a0的值写进**stimecmp**。写完之后闹钟就定在一秒后。是**设置中断过程的第一次**，点火

    这里直接把 10000000 写死了，等于 clock.c 里 TIMECLOCK 的值。你以后要是改了那个值，记得这里也改。

    ​        和第二部分一样的置位套路，不过掩码是0x2，置 sstatus 的 SIE 位，sstatus 是**全局开关**。打开之后时钟中断CPU才会响应。SIE 在 bit 1。同样先 li 再 slli 再 csrs。

    ​        最后call 跳转到main函数

    ​        然后进入后面的栈空间创建

    **顺序不能乱**

    stvec 必须在开中断之前设。要是先开了 sstatus[SIE]，而 stvec 还是 0，之间来了一个时钟中断，CPU 就跳到地址 0 去执行，直接崩。

    sie 要在 sstatus 之前开，这是逻辑顺序：sie 决定哪类中断被允许，sstatus 决定总开关。先配好具体类别，再打开总闸，这样总闸一开就是确定的配置。

    **一个预期中的报错**

    改完 make，链接会失败，报 undefined reference to `_traps`。这是正常的，因为 entry.S 还没写，stvec 那个符号无处可寻。



1. entry.S编写

    store doubleword

    - sd x1，8(sp) 将x1的值写道sp+8的位置，占8个子节；

    - sp执行完addi后是新值，所以要先减去264，回到中断前的值，再存入栈中；

    - spec为什么存？

        sepc 是硬件在 trap 发生时自动写好的，存着被打断的那条指令的地址。

    - csrr 是伪指令。 csrr rd，csr 展开成 csrrs rd，csr，x0，只读。x0恒为0

        <img src="./assets/About_Lab/csr_insts.png" alt="Table of RISC-V CSR read/write instructions" style="zoom:50%;" />

    

2. trap处理函数

    先判断是中断还是异常，异常就打印未处理异常；是中断再看编号，等于5说明是时钟中断，打印并重设；否则是其他中断

    S态时钟中断编号

    <img src="./assets/About_Lab/intr_codes.png" alt="RISC-V interrupt cause codes table" style="zoom:50%;" />

    

    <img src="./assets/About_Lab/timer_intr_flow.png" alt="Timer interrupt handling sequence overview" style="zoom:50%;" />

    **怎么判断是时钟中断**

    scause 的高位是标志位。最高位为 1 表示这次是 interrupt，为 0 表示 exception。

    剩下的低位是原因编号。S 态的时钟中断编号是 5，叫 STIP，也就是 supervisor timer interrupt pending。

    所以判断逻辑就是两步：先看最高位是不是 1，是的话再看低 8 位是不是 5。



### 实验过程

标题：RV64内核引导与时钟中断处理



​	



Q6：

1. debug启动以及gdb；

2. ``` bash
	b get_cycles() #函数前
	
	c
	finish
	#循环个几次,看返回的time的值
	```



Q3：

```bash
b sbi_ecall

c
disassemble sbi_ecall #找ecall地址

b *0x000000008020024c #ecall
c

info registers a0 a1 a6 a7 
#ecall后。a0-错误码 a1-返回值 a6-function ID a7-EID 扩展模块编号
c / si
info registers a0 a1 a6 a7
```



## Lab2

1. 首先是提到物理内存的管理，主要是文件`mm.c`（memory management），详细可以看代码注释；

2. 修改文件`defs.h`（definitions），用来给操作系统配置工具箱和系统参数。因为C语言本身没有直接操作CSR regs的语法，所以这里需要用内联汇编为两个宏，可以让其他C文件随时调用。

3. 关于\_start\_kernel：启动内核；\_ekernel（end-kernel）：内核程序占用终点

	内核本身确实是一直运行的死循环，但是我们编译的这个程序本身也有大小，是有边界的。对于QEMU，其默认的环境大小是128MB，所以剩余的空间都是空白内存，用使用来mm-init切块。

	eg：

	```text
	0x80000000：物理内存起点。OpenSBI固件运行区
	|
	|
	0x80200000：_start/_kernel启动内核
	|
	|
	0x80205000：假如说是_ekerrnel位置，内核程序终点
	|
	|
	0x88000000：物理内存终点
	```

4. 修改proc.h（process）：

	- 定义一些常量宏，

	- PCB结构定义。同时牵扯到了思考题1，为什么只保存s0-s11，主要是调用者保存和被调用者保存的区分；

	- 运行栈（run stack）的地址结构和划分，解决一页装下一个线程的问题；

		```text
			以下是一个线程的运行栈
		高	——————————————
				｜	｜
				｜	｜
		   	 ——————————————
		   	  task-struct		
		低	——————————————
		```



5. 线程分配以及一些额外处理

	- OS本身就是一个thread，但是我们自启动后没有位它分配一个task-struct，所以第一步是为其分配一个线程ID，我们将其记作线程idle，PID=0；
	- current是一个全局指针；

6. 什么是dummy()函数？

	是我们实验中的测试函数，一个死循环，用来显示当前正在处理线程信息；

	同时，因为一个新线程没有历史状态记录，所以首次切换到该线程的时候，无法读取历史状态进行恢复，需要在初始化的时候给定一个地址，也就是这里的dummy函数位置，让首次切换进入到该函数执行；

7. 理解一下 text.entry，.adta，即代码段、数据段等信息，在Entry.S文件中

8. 一些操作缩写，如ret，sres，mret，等，以及各种CSR regs

9. 线程切换

	分为上下两层理解：上层是C函数switch-to，用来做决策；底层汇编\_\_switch-to用来进行实际的硬件操作；

	C调用底层的\_\_switch-to汇编函数时，用到`prev`和`next`两个参数，分别进入寄存器`a0`和`a1`

	Task-struct结构：前面8*4bytes信息，后面有ra，sp，s[12]寄存器的存放。

10. 验收

	注意各个寄存器对应的值



## Lab3

### 实验简介

实验核心：虚拟内存管理（Virtual Memory，VM）

前沿：Lab2中我们实现了操作系统对于多个线程的调度，目前这些线程都是内核线程（即在内核进程下跑的若干不同线程），它们共享内核地址空间。

虚拟内存的优点：

- 线程隔离

- 权限控制

	有些指令是只读可执行的，全局变量是可读可写不可执行的，常量是只读的；这些需要物理内存从硬件层级进行操作拦截；

- 碎片化空间控制

	程序想要连续的100MB空间，物理空间就得提供100MB连续空隙，但是虚拟内存不需要这么高的要求，碎片化空间也可以被连续控制；

虚拟内存实现了这样的效果：

- 每个程序都以为自己独占整个内存空间，并且内存空间得到了扩充；
- 每次程序用指针访问内存时，CPU 内置的 MMU（内存管理单元） 自动在硬件层面查一张字典（页表 Page Table），将虚拟地址瞬间翻译成物理地址；
- 如果查字典发现这页没有权限（比如试图往只读代码段写数据），MMU 立即触发 Page Fault（缺页异常） 报告给操作系统。



### Sv39分页模式

1. 虚拟内存布局

	实验中使用的布局是RISC-V Linux Kernel v5.16 前 Sv39 的内存布局。

	<img src="./assets/About_Lab/sv39_vm_layout.png" alt="RISC-V Sv39 virtual memory layout" style="zoom: 67%;" />

	其中的低位部分叫做用户空间 user place，高位部分叫做 kernel space，中间是非法地址。因为我们**还没引入用户态程序（Lab4中）**，所以只需要关注kernel space。
	
	为什么这么分，后面有详细解释。

2. 虚拟内存范围

  我们的寄存器是64位的，所以理论上我们可以用寄存器写下从 `0x0` 到 `0xFFFFFFFFFFFFFFFF` 的任意一个数字，所以虚拟地址的范围也就是寄存器能够表示的值范围，即[0x0 ~ 0xFFFFFFFFFFFFFFFF]

  这里的范围更准确来说是“空间范围”，不是真的大小，比如在QEMU中，我们只有128MB内存以一页4KB来算，一共32768个物理页。但是我们的空间却给到了256GB，操作系统又在其中挑选了一小片号码，比如说0xffffffe000200000。操作系统在页表上记住这个虚拟地址和物理地址的映射关系，这样就实现了虚拟地址的使用。而如果cpu访问一个没有等级的虚拟地址，MMU查簿子没有发现这个的映射物理地址，就会给出缺页异常。

2. **RISC-V Sv39分页模式**

  - 其中的Sv是 **Supervisor Virtual Address**（特权级虚拟地址机制）的缩写；

  - 39的意思是虚拟地址中，硬件真正使用的只有低39位，而$2^{39}=512GB$；虽然64 位 CPU 寄存器能给出64 位的地址，但实际上根本用不完 $2^{64}$（16EB）这么庞大的内存；

  	剩余的25位用来做符号扩展。其中，第38位（默认从第0位算起），也就是39位中的最高位，具有统领地位：

  	1. **如果第 38 位是 0**：那么高位的第 39 位到 63 位**必须无条件全补 0**；当 63~39 全为 0 时：范围是 `0x0000000000000000 ~ 0x0000003fffffffff`（低 256GB），规划给未来的 **用户空间（User Space）**；
  	2. **如果第 38 位是 1**：那么高位的第 39 位到 63 位**必须无条件全补 1**；当 63~39 全为 1 时：范围是 `0xffffffc000000000 ~ 0xffffffffffffffff`（高 256GB），规划给 **内核空间（Kernel Space）**；

  	对于高位即不全是0也不全是1的情况，CPU硬件会直接判定为非法地址。

  	需要强调的是，内核自身也运行在虚拟地址上（High-half Kernel），称为高半核架构。

  	在内核空间中，有一段区域叫做 **直接映射区（Linear/Direct Mapping Area）**：就是内核把所有物理内存整体搬家，映射到高地址的 `0xffffffe000000000 ~ 0xffffffff00000000`（124GB 区域），满足线性公式：
  	$$\text{VA} = \text{PA} + \text{PA2VA\_OFFSET}$$
  	其中偏移量：$\text{PA2VA\_OFFSET} = 0\text{xffffffe000000000} - 0\text{x80000000} = 0\text{xffffffdf80000000}$。

3. **satp寄存器**

  satp（Supervisor Address Translation and Protection Register）是 RISC-V 中控制虚拟内存分页模式的寄存器，可以理解为虚拟内存管理的总开关。

  结构如下：

  <img src="./assets/About_Lab/satp_format.png" alt="RISC-V satp register bit layout" style="zoom: 33%;" />

  - **MODE字段**

  	最高的4位，总开关，决定是否使用虚拟地址，以及具体的对应模式。

  	<img src="./assets/About_Lab/satp_modes.png" alt="RV64 satp MODE field encoding table" style="zoom:33%;" />

  	我们的实验中需要赋为8，只要修改后，整个CPU的MMU硬件会全局生效。从这时刻开始，所有S、U态的指令，都需要经过MMU查页表翻译为物理地址。

  - **ASID（Address Space Identifier）**

  	中间的16位，用来区分进程。

  	因为虚拟地址中少不了TLB快表（即虚拟地址的缓存），专门缓存最近映射过的虚拟地址->物理地址。存在一种情况，两个进程的代码中都有一个变量在虚拟地址0X1000，但是它们在物理地址上是不同的两个地方。如果没有ASID，下一个进程会误用上个进程残留的映射，导致串台。ASID负责给TLB缓存条目贴标签，区分是不同进程的0X1000，切换进程时只需要改一下stap.ASID即可，TLB缓存不需要全部清空。

  - **PPN （Physical Page Number）**

  	低44位内容，翻译过来是物理页号，表示根页表的物理地址。

  	在Sv39中，虚拟地址和物理地址结构如下规定和切分：

  	<img src="./assets/About_Lab/sv39_va_pa.png" alt="Sv39 virtual and physical address bit fields" style="zoom:33%;" />

  	也就是说对于64位的地址内容，虚拟地址只有低39位有效，物理地址只有低56位有效。即然物理地址是56位，那么为什么我们只存储了44位的PPN，而不直接存这个物理基地址呢？

  	1. 首先，对于页表，其在物理内存中要严格以4KB/4096Byte对齐；
  	2. 4KB对齐的地址，其hex写法末尾一定是000；
  	3. 既然这低12位恒为0，那么如果都塞进寄存器就显得有些浪费，所以规定寄存器只存储去除这低12位0的有效编号
  	4. 当MMU去读内存的页表时，会自己在硬件电路上将PPN左移12位，即：PPN<<12

4. Sv39页表结构以及页表项

  Sv39支持三级页表结构。

  结合前面的虚拟地址结构和切分，其中的VPN（virtual page number）代表了每级页表的虚拟页号，PPN分别代表了每级页表的物理页号，低12位表示页内偏移。

  页表项（PTE：page table entry）如下：

  <img src="./assets/About_Lab/sv39_pte.png" alt="Sv39 page table entry bit layout" style="zoom:33%;" />

  <img src="./assets/About_Lab/sv39_pte_flags.png" alt="Explanation of common Sv39 PTE flag bits" style="zoom:33%;" />

  <img src="./assets/About_Lab/sv39_page_walk.png" alt="Sv39 three-level page table walk diagram" style="zoom:33%;" />

  整个查表过程如下：

  1. 每个页表项式64位，即8字节；

  2. 每一页有4KiB，4096字节，可以容纳512个页表项；

  	> KiB(kibibyte)和KB(Kilobyte)的进制单位不一样，前者是国际单位制（SI）1024，后者是IEC二进制前缀标准 1000。
  	>
  	> 是为了避免混淆

  3. satp的PPN存的是一级页表的物理页号；

  4. 找到一级页表后，根据VPN[2]找到其中具体的页表项；

  5. 根据页表项的标志位判断相关状态，然后再做决定，比如V=0时会产生page fault

  6. 页表项的PPN记录了下一级页表的物理地址，即二级页表，找到二级页表后，根据VPN[1]来确定具体项，再根据PPN求出三级页表的物理地址；

  7. 最后在三级页表中，根据VPN[0]确定具体项，该项的PPN就是我们要找的数据的物理地址；

  判断叶子节点的方式：

  - 当 $R=0，W=0，X=0$ 时：此 PTE 是**非叶子节点**（目录指针），它指向下一级页表的物理基地址；
  - 当 $R，W，X$ 中至少有一位是 1 时：此 PTE 是**叶子节点**，直接映射到了最终的物理页！

  > 这里有个问题：既然每个页表项中的PPN我们都是直接拿出来用的，为什么还要专门分为PPN[2],PPN[1]PPN[0]三段呢？
  >
  > 这主要是为了支持大页（superpage），因为Sv39支持查表提前结束，**只要遇到一个 R/W/X 不全为 0 的叶子 PTE 就立刻停下**，一共有三种页大小。
  >
  > - 4KiB：因为页内偏移只需要4096字节，即$2^{12}$，所以offset就够用，全部44位PPN都用来做页地址区分；
  > - 2MiB：不常用，将VPN[0]部分和offset拼起来，共21位，用于页内偏移；
  > - 1GiB：1GiB内偏移需要30位，所以需要将VPN[0]和VPN[1]都留下来，和offset组成偏移，只保留PPN[2]作为页的物理地址；
  >
  > 整个理解如下：
  >
  > 1. 因为空间被我们逻辑上分为了一页一页的内容，而虚拟地址和物理地址的映射只有页位置的差别，页内偏移是不变的，所以虚拟地址的offset保留到最后给物理地址补充即可。
  > 2. 对于4KiB大小的页，地址对齐意味着低12位全为0，实际上也就是说低12位是页内偏移的操作空间，所以原始的12位offset就足够了。换到1GiB大小的页，就得用30位的offset，所以虚拟地址只保留VPN[2]，找到这个大页，剩下的都作为offset用，恰好30位。2MiB页也是同理。
  >
  > 本次实验中就用到了1GiB大页。



### 实验过程

1. **修改`defs.h`**

	添加：

	```C
	#define OPENSBI_SIZE (0x200000)  //物理内存从0x80000000起，M态固件OpenSBI的大小，所以内核真实起点是0x80200000
	
	#define VM_START (0xffffffe000000000) //线性直接映射区的起点
	#define VM_END (0xffffffff00000000)
	#define VM_SIZE (VM_END - VM_START)
	
	#define PA2VA_OFFSET (VM_START - PHY_START) //从物理地址到高半核虚拟地址的偏移量
	```

	> defs.h文件可以理解为宏定义文件，更准确地说是操作系统内核对于操作硬件的配置。这里面用内联汇编宏，写了硬件寄存器的控制方法，规定了系统的内存大小，边界，offset这些。算是给C语言提供控制硬件的能力

2. **再理解链接脚本`vmlinux.lds`**

	本次实验从repo拉取下来新的lds文件即可，是一个补丁。

	编译器负责将.c、.S文件编译成独立的.o文件，每个.o文件都有：

	1. 代码段：.text
	2. 常量段：.rodata；
	3. 变量段：.data；

	链接脚本就是给链接器ld看的图纸，规定如何将编译好的一堆.o文件拼装成最终的vmlinux，并精确规定每一段代码、数据应该放在哪个地址。

3. **关于PIE**

	PIE 全称是 Position-Independent Executable（位置无关可执行程序）；

	平时我们在 Linux 里写普通的用户态应用程序（比如一个 hello.c），GCC 默认都会开启 PIE；它的作用是防黑客攻击（地址随机化 ASLR）：让程序每次运行的时候，代码可以被操作系统随便丢在内存的任何随机角落里跑，依然能正确找到自己的变量；

	它怎么做到这一点的呢：

	GCC 会在程序里偷偷建一张“总服务台登记表”，叫 GOT 表（Global Offset Table，全局偏移表）

	以后程序里只要想找某个变量的地址（比如汇编里的 `la sp，boot_stack_top`），编译器不会去死记硬背相对距离，而是生成指令：    

	1. `auipc`：先跑到 GOT 表这个服务台；
	2. `ld sp，32(sp)`：从服务台的小抽屉里，把预先写好的绝对地址读出来

	而我们的链接脚本已经把内核的所有符号（包括启动栈顶 `boot_stack_top`），全部算成了**高半核虚拟地址（`0xffffffe00020xxxx`）**；

	因此，编译器在 GOT 表的小抽屉里，白纸黑字写下的就是：`0xffffffe00020xxxx`！

	灾难发生了：

	1. 电脑刚通电，CPU 还在物理内存裸奔（PC 处于 `0x80200000` 附近），**此时根本还没开启 MMU 虚拟内存**；
	2. 执行第一句 `la sp，boot_stack_top`，CPU 跑去查 GOT 表，从抽屉里取出了一个高半核虚拟地址 `0xffffffe0...` 塞进了栈指针 `sp`；
	3. 下一条指令（比如调用函数需要压栈），CPU 试图把数据写入 `sp` 指向的高地址；
	4. 但此时硬件分页开关还没开，CPU 根本不知道这个高地址映射到哪，**硬件瞬间抛出致命错误，直接卡死死机！**



- **开始虚拟内存映射**

4. 





过程理解：

1. CPU 在物理地址执行 `_start`，准备好物理栈，执行 `call setup_vm`；

2. `setup_vm`（C 语言）在物理内存里静静地把 `early_pgtbl` 数组写上了等值映射和高地址映射；

3. 执行 `call relocate`：CPU 跳进汇编函数，把返回地址 `ra` 偷偷改成了高地址 `0xffffffe00020xxxx`；

4. 汇编把 `early_pgtbl` 填进 `satp`，**分页开启**！

5. 汇编执行最后一条 **`ret`**：    

	- `ret` 本质就是跳转到 `ra`；
	- 既然刚才 `ra` 已经被偷梁换柱成高半核地址了，**CPU 这一跳，直接顺理成章地降落在了 `0xffffffe00020xxxx` 高半核虚拟空间！**

	从此之后，`_start` 后面的 `call mm_init`、`call task_init` 全部稳稳当当运行在虚拟世界中了！



1. 

	





---

### 三、 关于 PIE（位置无关代码）的避坑细节：为什么要加 `-fno-pie`？

1. **什么是 PIE 与 GOT？**
   - 默认情况下 GCC 编译器为了安全性，会生成“位置无关代码（PIE）”；
   - 它的做法是把变量或函数的绝对地址集中放在一张**全局偏移表（Global Offset Table，GOT）** 里；
   - 汇编里的 `la sp，boot_stack_top` 会被翻译成两步：先 `auipc` 找到 GOT 表，再从 GOT 表里 `ld sp，32(sp)` 取出真实地址。
2. **为什么在内核启动时是致命毒药？**
   - 链接脚本 `vmlinux.lds` 编译出来的符号（如 `boot_stack_top`）全部都是高半核虚拟地址（`0xffffffe0...`）；
   - 在我们还没开启虚拟内存之前，CPU 还在物理内存裸奔（`0x8020...`）；
   - 如果此时从 GOT 表读出一个高地址 `0xffffffe0...` 赋给 `sp`，下一条 push 指令就会直接往高地址非法写入，此时根本没有页表，瞬间当场死机！
3. **解决方案**：在 Makefile 的编译选项中增加 **`-fno-pie`**。
   - 此时 `la sp，boot_stack_top` 会直接被编译成 `auipc + addi/mv`，直接依赖于当前 `PC` 进行相对计算；
   - 无论是否开启分页，相对寻址永远都能准确算出当前物理环境下的正确相对地址。

---

### 四、 为什么要“分两阶段”开启虚拟内存？（实验核心精髓）

开启虚拟内存有一个经典的“鸡生蛋还是蛋生鸡”困境：
- 建立完整的三级页表需要调用 `kalloc()` 动态申请物理页，而 `kalloc()` 和整个内核栈此时还在物理地址上；
- 如果直接开分页，开启的瞬间，当前正在执行指令的 `PC` 寄存器里存的还是物理地址 `0x8020xxxx`。如果页表里没有映射这个物理地址，CPU 下一条指令就会因为找不到映射而立刻爆炸（Instruction Page Fault）！

为了平滑过渡，操作系统设计了精巧的**两阶段映射**：

#### 阶段一：`setup_vm` + `relocate`（1GB 巨页跳板映射）
- **设计思想**：极简、直接，用一个 4KB 的全局静态数组 `early_pgtbl[512]` 当作根页表；
- **1GB Megapage 映射**：
  - Sv39 模式下，根页表（Level 2）每一个表项如果直接作为叶子节点（$R/W/X \ne 0$），它覆盖的范围就是 $2^{9+9+12} = 2^{30} = 1\text{GB}$！
  - 我们物理内存总共只有 128MB，根本不需要三级页表，在根页表上填两个 1GB 巨页表项就能通通罩住！
- **建立“双重映射”**：
  1. **等值映射（Identity Mapping）**：把虚拟地址 `0x80000000` 映射到物理地址 `0x80000000`（表项下标为 $(0\text{x80000000} \gg 30) = 2$）；
  2. **高地址映射（Linear Mapping）**：把虚拟地址 `0xffffffe000000000` 同样映射到物理地址 `0x80000000`（表项下标为 $(0\text{xffffffe000000000} \gg 30) = 384$）；
- **`relocate` 的汇编飞跃**：
  1. 将返回地址 `ra` 和栈指针 `sp` 加上 `PA2VA_OFFSET`，让它们瞬间变成高半核虚拟地址；
  2. 执行 `sfence.vma zero，zero` 确保页表写入对硬件生效；
  3. 将 `early_pgtbl` 的物理地址写入 `satp`（MODE=8，开启 Sv39）；
  4. 此时 MMU 开启，但因为我们做了等值映射，当前还在 `0x8020xxxx` 物理地址的 PC 依然能被正确翻译，指令流完全不中断！
  5. 执行 `ret`！因为第一步已经把 `ra` 改成了高地址，`ret` 执行的一瞬间，PC 瞬间空降到 `0xffffffe00020xxxx` 高半核虚拟空间！**虚拟内存平滑过渡大功告成！**

#### 阶段二：`setup_vm_final`（精细化三级页表映射）
- 此时 CPU 已经完全运行在虚拟地址了，我们可以从容地进行内存初始化：
  1. 调用 `mm_init()`：此时内核符号都在虚拟地址了，将空闲内存释放的结束边界更新为虚拟地址 `VM_START + PHY_SIZE`；
  2. 初始化真正的根页表 `swapper_pg_dir`；
  3. 通过 `create_mapping` 函数动态调用 `kalloc()` 逐级分配页表，实现按段精细授权：
     - **`.text` 代码段**：权限设置为 `R | X | V`（可读、可执行、禁止写入！）；
     - **`.rodata` 只读数据段**：权限设置为 `R | V`（只读、禁止执行、禁止写入！）；
     - **其他物理内存（数据段、bss、内核堆栈）**：权限设置为 `R | W | V`（可读、可写、不可执行！）；
  4. 写入新的 `satp` 指向 `swapper_pg_dir`，执行 `sfence.vma` 刷新 TLB；
  5. **彻底撤销低地址等值映射**！此时低地址变为非法区域，用户与内核边界正式确立。









## Lab4

Lab3跑的是1个idle和31个内核线程，全程在S态；

Lab4的核心是要跑起来用户态应用程序，实现1个idle和4个用户态进程，要实现平常在U态，异常后中断切回S态；

每个进程有私有页表，并且有两个栈：私有用户态栈和私有内核态栈。

### 实验过程

1. 修改vmlinux.lds

	





### 一、 全局图景：从 Lab 3 到 Lab 4 究竟跨越了什么？

如果说 Lab 3 是把操作系统内核自己“搬进了高半核虚拟世界”，那么 Lab 4 就是要真正**在操作系统之上跑起互相隔离的用户态应用程序（U-Mode）**。先对比一下两个实验的核心差异：

| 维度 | Lab 3（内核线程） | Lab 4（用户态进程） |
| :--- | :--- | :--- |
| 运行特权级 | 全程 **S-Mode**（内核态） | 平时在 **U-Mode**（用户态），陷入异常/系统调用/时钟中断时切回 **S-Mode** |
| 任务数量 | `1` 个 idle + `31` 个内核线程 | `1` 个 idle + `4` 个用户态进程（`NR_TASKS = 1 + 4`） |
| 页表与地址空间 | 所有线程共用一张内核页表 `swapper_pg_dir` | 每个进程拥有**私有页表 `task->pgd`**：低半区各自独立（`PTE[U]=1`），高半区复制内核页表（`PTE[U]=0`） |
| 栈配置 | 每个线程只有 1 个 4KB 内核栈 | 每个进程有 **2 个栈**：私有用户态栈（`USER_END` 往下）+ 私有内核态栈（`task[i] + PGSIZE`） |
| 代码来源 | 内核自己写好的 C 函数 `dummy()` | `user/` 目录独立编译的应用程序（内嵌于内核 `.data` 段 `_sramdisk ~ _eramdisk`） |
| 加载方式 | 直接执行 `dummy` 函数 | 两阶段推进：**阶段一**运行纯二进制 `uapp.bin` $\rightarrow$ **阶段二**解析并加载 ELF 文件 `uapp` |

> **为什么用户程序 `uapp` 要先通过 `uapp.S` 塞进内核的 `.data` 段（`_sramdisk ~ _eramdisk`）？**
>
> 因为到 Lab 4 为止，我们的 OS 还没有实现磁盘驱动和文件系统，内核没法从硬盘里读出 `/bin/uapp` 文件。于是我们在编译内核时，用汇编指令 `.incbin` 直接把编译好的用户程序字节流打包进内核的 `.uapp` 节，放在 `.data` 段末尾，并用 `_sramdisk` 和 `_eramdisk` 两个符号把它的起止虚拟地址标出来。内核启动时只需要像读内存数组 `extern char _sramdisk[]` 一样，就能直接拿到用户程序的全部内容（也就是一个内存版临时磁盘 ramdisk）。

---

### 二、 动手前必须吃透的 5 个核心底层机制

在写第一行代码之前，必须先把下面 5 个底层逻辑理顺，否则后面改 `entry.S`、`proc.c` 和 `trap.c` 时很容易迷失在寄存器里。

#### 1。特权级切换与 `sstatus` 的 4 个关键位（`SPP`、`SUM`、`SIE`、`SPIE`）

CPU 从内核态 S-Mode 跳转到用户态 U-Mode，全靠一条 `sret` 指令；而 `sret` 跳转去哪里、跳转后是什么权限，由 CSR 寄存器控制：

- **`sepc`**：决定 `sret` 跳回到哪个地址执行（刚启动用户进程时设为程序入口虚拟地址）。
- **`sstatus.SPP`（bit 8，Supervisor Previous Privilege）**：
  - `SPP = 0`：表示陷入前是 U-Mode，执行 `sret` 时硬件会自动把特权级**降回 U-Mode**；
  - `SPP = 1`：表示陷入前是 S-Mode，执行 `sret` 时硬件会**保持在 S-Mode**。
  - 因此初始化用户态进程时，必须把 `task->thread.sstatus` 中的 `SPP` 位置 **0**！
- **`sstatus.SUM`（bit 18，mask 为 `1UL << 18`，Permit Supervisor User Memory access）**：
  - RISC-V 硬件默认**禁止 S-Mode 直接读写 `PTE[U]=1` 的用户页**，防止内核不小心踩坏用户内存或者被用户恶意诱导越权读取；
  - 但是在 `sys_write(fd，buf，count)` 中，内核处在 S-Mode，却需要读取用户传过来的指针 `buf` 里的字符串内容；
  - 把 `sstatus.SUM` 置 **1** 后，允许 S-Mode **读取或写入**带有 `U=1` 标记的用户页（注意：无论 `SUM` 是否为 1，S-Mode 永远不能**执行** `U=1` 页面上的指令）。
- **`sstatus.SIE`（bit 1）与 `SPIE`（bit 5）的微妙变化**：
  - Lab 4 要求把 `head.S` 里最后开启 `sstatus.SIE = 1` 的代码注释掉！
  - **目的**：让 CPU 在 S-Mode 下（例如在 `start_kernel()` 执行首次 `schedule()` 或在内核处理系统调用时）处于**关中断**状态，不会在内核态中途被时钟中断打断；
  - **疑问：关了 `sstatus.SIE`，用户程序跑起来后还会收到时钟中断吗？**
  - **答案是会！** 根据 RISC-V Privileged Spec 第 3.1.6.1 节的规定：当处理器运行在较低特权级（这里是 $x = \text{U}$）时，所有**更高特权级（$y = \text{S} > \text{U}$）的中断永远处于全局开启状态**，无论高特权级的 `sstatus.SIE` 或 `SPIE` 设成 0 还是 1！所以用户进程一旦进入 U-Mode，照样会正常触发 S 态时钟中断切回内核调度，无需刻意置 `SPIE = 1`。

#### 2。独立用户页表 + 共享高半核 + `PTE[U]` 权限隔离

每个用户进程都有自己的顶级页表 `uint64_t *pgd`，它的 512 个顶级页表项覆盖低地址和高地址两部分：

```text
                进程私有顶级页表 task->pgd（512 项，共 4KB）
  ┌─────────────────────────────────────────────────────────────────────┐
  │ 索引 0 ~ 255（虚拟地址 0x0000000000000000 ~ 0x0000003fffffffff）     │
  │   → 进程私有用户空间（UAPP 代码/数据 + 用户栈）                          │
  │   → PTE[U] = 1（U-Mode 可访问，各进程指向完全不同的物理页，彼此隔离）    │
  ├─────────────────────────────────────────────────────────────────────┤
  │ 索引 256 ~ 511（虚拟地址 0xffffffc000000000 ~ 0xffffffffffffffff）   │
  │   → 复制自 swapper_pg_dir 的内核高半核映射                             │
  │   → PTE[U] = 0（U-Mode 无权访问，一旦越界访问内核地址立刻触发 Page Fault）│
  └─────────────────────────────────────────────────────────────────────┘
```

- **为什么要把内核页表 `swapper_pg_dir` 复制到每个进程的 `pgd`？**
  当用户程序执行 `ecall` 或触发时钟中断时，CPU 硬件瞬间从 U-Mode 切换到 S-Mode 并跳到 `stvec`（即位于高地址 `0xffffffe0...` 的 `_traps`），注意：**硬件陷入 Trap 时并不会自动帮你切换 `satp`**！正因为每个进程的 `pgd` 里都提前拷贝了 `swapper_pg_dir` 的高半核映射（仅拷贝这一张 4KB 根页表即可，下面挂着的内核二级、三级页表大家共用同一套指针），陷入内核那一瞬间 MMU 依然能直接翻译 `_traps` 和所有内核数据结构！
- **权限位对照与经典的 ELF 位序反转陷阱**：
  Sv39 页表项低 8 位的排列顺序从高到低是 `D A G U X W R V`：

| 场景 | 权限组合（二进制 `U X W R V`） | 十六进制 `perm` | 说明 |
| :--- | :--- | :--- | :--- |
| 阶段一：纯二进制 `uapp.bin` | `1 1 1 1 1` | `0x1f` | 代码与数据混在一起，需要用户可读可写可执行 |
| 用户态栈 `[USER_END - PGSIZE，USER_END)` | `1 0 1 1 1` | `0x17` | 用户可读可写，但**不可执行（$X=0$）** |
| 阶段二：ELF Segment 映射 | 按 `phdr->p_flags` 动态计算 | 动态值 | 必须把 `PF_R`/`PF_W`/`PF_X` 转换成 PTE 对应位 |

> **极易踩坑警告（ELF `p_flags` 与 RISC-V PTE 位序正好相反！）**：
> 在 `elf.h` 中，`PF_X = 0x1`（bit 0）、`PF_W = 0x2`（bit 1）、`PF_R = 0x4`（bit 2），顺序是 **R-W-X**；
> 而在 RISC-V Sv39 PTE 中，`V = 1`（bit 0）、`R = 2`（bit 1）、`W = 4`（bit 2）、`X = 8`（bit 3）、`U = 16`（bit 4），顺序是 **X-W-R-V**！
> 千万不能直接把 `phdr->p_flags` 左移拼进 PTE，必须逐位判断再按位拼装：`perm = 0x11`（先置 `U | V`），若含 `PF_R` 则 `|= 0x2`，若含 `PF_W` 则 `|= 0x4`，若含 `PF_X` 则 `|= 0x8`。

#### 3。单 `sp` 架构下的双栈切换铁律（`sp` 与 `sscratch`）

RISC-V 只有一个栈指针寄存器 `sp`，但每个用户进程必须隔离用户栈和内核栈（否则用户只要把 `sp` 设成非法地址或内核地址再 `ecall`，就会直接把内核搞崩溃）。因此 Lab 4 利用 `sscratch` 维持一条**全局不变量**：

```text
  【运行在 U-Mode 时】                  【运行在 S-Mode 时】
  ┌───────────────────────────┐        ┌───────────────────────────┐
  │ sp       = USER_STACK     │        │ sp       = KERN_STACK     │
  │ sscratch = KERN_STACK (≠0)│        │ sscratch = 0              │
  └───────────────────────────┘        └───────────────────────────┘
```

- **进入 `_traps` 时的分流判断**：
  刚陷入 `_traps` 的第一条指令时，根本不知道刚才 CPU 是从 U-Mode 进来的还是从 S-Mode 进来的（而且如果来自 U-Mode，`sp` 还指向用户栈，绝对不能直接 `addi sp，sp，-...` 和 `sd` 写内存，那样会污染用户栈甚至触发缺页）。
  **破解方法**：用一条不破坏任何寄存器的交换指令做原子探测：
  1. 执行 `csrrw t0，sscratch，t0` 把 `sscratch` 原值换进 `t0`（原 `t0` 暂存在 `sscratch`）；
  2. 如果 `t0 == 0`（`beqz t0，from_kern`）：说明刚才本来就在 **S-Mode**，只需再执行一次 `csrrw t0，sscratch，t0` 换回各自的原始值即可，`sp` 已经是正确的 `KERN_STACK`，`sscratch` 也仍是 `0`；
  3. 如果 `t0 != 0`（`from_user`）：说明刚才在 **U-Mode**，此时 `t0` 里就是 `KERN_STACK`，而 `sscratch` 里暂存着用户态的 `t0`！只需小心把两套寄存器归位：先 swap 回 `t0` 和 `sscratch`，再 swap `sp` 和 `sscratch`（此时 `sp` 变为 `KERN_STACK`，`sscratch` 变为 `USER_STACK`），接着在内核栈分配 `pt_regs` 帧，再从 `sscratch` 取出 `USER_STACK` 存进 `pt_regs->sp`，最后执行 `csrw sscratch，zero` 把 `sscratch` 清 0，正式恢复成 S-Mode 不变量！
- **退出 `_traps` 时的分流恢复**：
  `sret` 返回前必须检查保存在 `pt_regs` 中的 `sstatus` 的 `SPP` 位（第 8 位，掩码 `0x100`）：
  - 如果 `SPP == 0`（要返回 **U-Mode**）：在恢复通用寄存器前，把当前用完的内核栈顶（`sp + PT_SIZE`）重新写回 `sscratch`，最后再 `ld sp，16(sp)` 恢复用户栈，使得 `sret` 那一瞬间恢复成 `sp = USER_STACK，sscratch = KERN_STACK`；
  - 如果 `SPP == 1`（要返回 **S-Mode**）：`sscratch` 必须继续保持 `0`，直接恢复内核 `sp` 并 `sret`。

#### 4。`pt_regs` 栈帧布局与 RISC-V 系统调用约定

在 `_traps` 中需要把 32 个通用寄存器和 `sepc`、`sstatus` 连续压入内核栈顶，并在调用 `trap_handler` 时额外传入栈顶指针 `regs`（作为第 3 个参数放进 `a2`）。以最紧凑的 `34 * 8 = 272` 字节（恰好是 16 字节的整数倍，满足 RISC-V ABI 栈对齐要求）为例：

```text
  High Addr ──► ┌──────────────────────────┐  原始 KERN_STACK（sp + 272）
                │ sstatus       (264(sp))  │
                │ sepc          (256(sp))  │
                │ x31 (t6)      (248(sp))  │
                │ ..。                     │
                │ x17 (a7)      (136(sp))  │ ◄── 存放系统调用号 (64 / 172)
                │ ..。                     │
                │ x12 (a2)      (96(sp))   │ ◄── SYS_WRITE 第3参数 count
                │ x11 (a1)      (88(sp))   │ ◄── SYS_WRITE 第2参数 buf
                │ x10 (a0)      (80(sp))   │ ◄── 第1参数 fd / 系统调用返回值写回此处！
                │ ..。                     │
                │ x2  (sp)      (16(sp))   │ ◄── 陷阱发生瞬间的原始 sp（用户栈或内核栈）
                │ x1  (ra)      (8(sp))    │
  regs (sp) ──► │ x0  (zero)    (0(sp))    │
  Low Addr  ──► └──────────────────────────┘
```

> **提示**：实验指导书片段里给出的 `-280(sp)` / `addi sp，sp，-296` 预留了额外的空间；实际编码时，总帧长选 `272` 还是 `296` 都可以（推荐 `272`，刚好 `34 * 8` 字节且 16 字节对齐），**唯一铁律是 `entry.S` 的存储偏移必须与 `struct pt_regs` 的字段顺序、偏移量完全一致**！

RISC-V 用户态发起系统调用的约定非常干净（在 `user/getpid.c` 和 `user/printf.c` 里已经写好）：
1. 系统调用号放入 `a7`：`SYS_WRITE = 64`，`SYS_GETPID = 172`；
2. 参数依次放入 `a0 ~ a5`；
3. 执行 `ecall` 指令：硬件自动把特权级升到 S-Mode，把 `ecall` 自己的地址写进 `sepc`，把 `scause` 设为 **`8`**（Environment call from U-mode），跳转到 `stvec`（`_traps`）；
4. 内核处理完后把返回值写入 `regs->x10`（即 `a0` 在栈帧里的备份），并**手动执行 `regs->sepc += 4`**，因为 `ecall` 属于异常而非普通函数调用，硬件保存的 `sepc` 指向 `ecall` 本身，如果不加 4，`sret` 回去后会原地再次执行同一个 `ecall` 陷入死循环！

#### 5。结合现有 Lab 3 代码的 3 个致命暗坑预警

对照你当前 `src/lab3` 的代码实现，动手写 Lab 4 前务必盯紧这 3 处地方：

1. **新版 Buddy System `kalloc()` 不再自动清零内存！**
   看 Lab 4 同步过来的 `arch/riscv/kernel/mm.c`：原来 Lab 3 的 `kalloc()` 里有 `memset((void *)r，0x0，PGSIZE)`，而现在 `kalloc()` 直接调用 `alloc_page()`，**分配出来的物理页里可能残留旧数据（脏字节）**！
   因此，在以下所有场景申请页面后，**必须手动 `memset(...，0，PGSIZE)`**：
   - `vm.c` 的 `create_mapping()` 申请新的二级、三级页表时（否则脏数据会被 MMU 当作合法 PTE 疯狂误读！）；
   - `task_init()` 为每个进程创建用户页表 `pgd`、申请用户栈时；
   - ELF 加载时 `[p_vaddr + p_filesz，p_vaddr + p_memsz)` 的 `.bss` 清零区间。
2. **`init/main.c` 里残留的 `csr_write(sscratch，0x12345678)` 必须删除或注释！**
   还记得 Lab 1/3 时为了测试 CSR 读写在 `start_kernel()` 写了这句吗？如果不删掉，S-Mode 下的 `sscratch` 就不是 `0`！一旦发生内核态中断，`_traps` 看到 `sscratch != 0` 会误以为是从用户态进来的，直接把 `sp` 切换成 `0x12345678`，瞬间崩溃！
3. **`task_init()` 不能把 `_sramdisk` 原地映射给 4 个进程！**
   查看 `user/getpid.c` 和 `user/printf.c` 可以发现它们都有全局变量（`int counter = 0`、`char buffer[1000]`、`int tail = 0`）。如果 4 个进程直接共享同一份物理页上的 `_sramdisk`，不仅 `counter` 会串台，多个进程还会互相覆盖 `printf` 的 `buffer`。所以必须为每个进程独立 `alloc_pages()` 拷贝一份专用的物理内存再做映射。

---

### 三、 逐步实现路线图（8 步边写边懂）

按“先跑通纯二进制 `uapp.bin` $\rightarrow$ 再升级 ELF 解析加载 `uapp`”两步走，每一步改完都能清晰知道它在整条链路上的作用。

#### Step 1：工程骨架搭建与 Buddy System 同步

1. **从 `os26-fall/src/lab4` 同步新增/替换文件**到你的工作目录：
   - 替换 `arch/riscv/Makefile`、`arch/riscv/include/mm.h`、`arch/riscv/kernel/mm.c`（引入 buddy system 与 `user/uapp.o` 链接）；
   - 新增 `include/elf.h` 和整个 `user/` 目录。
2. **修改 `arch/riscv/kernel/vmlinux.lds`**：在 `.data` 段内部 `_edata = .;` 之后按页对齐加入 `.uapp` 节，用 `_sramdisk` 和 `_eramdisk` 标出用户程序范围：
   ```lds
       。= ALIGN(0x1000);
       _sramdisk = .;
       *(.uapp .uapp*)
       _eramdisk = .;
       。= ALIGN(0x1000);
   ```
3. **修改 `arch/riscv/include/defs.h`**：新增用户虚拟地址空间起止宏，与高半核空间完全隔离：
   ```c
   #define USER_START (0x0000000000000000) // user space start virtual address
   #define USER_END (0x0000004000000000)   // user space end virtual address
   ```
4. **修改根目录 `Makefile`**：让 `all` 依赖先进入 `user` 编译出 `user/uapp.o`、`user/uapp.bin` 和 `user/uapp`，并在 `clean` 时清理 `user`（同时 `make run` 依赖的根目录构建就能顺畅链接 `../../user/uapp.o`）。顺便检查 `vm.c` 的 `create_mapping()`：在新分配 `pmd` 和 `pte` 页表页后立刻加上 `memset(pmd，0，PGSIZE)` 与 `memset(pte，0，PGSIZE)`！

#### Step 2：扩展进程控制块 `proc.h` 与汇编偏移对齐

修改 `arch/riscv/include/proc.h`：
- 将进程总数改为 1 个 `idle` + 4 个用户进程：`#define NR_TASKS (1 + 4)`（如保留 `#if TEST_SCHED` 兼容，也要确保默认 `NR_TASKS` 为 `1 + 4`）；
- `struct thread_struct` 新增 `sepc，sstatus，sscratch`；
- `struct task_struct` 新增 `uint64_t *pgd`（指向该进程私有顶级页表的内核虚拟地址）。

此时 `struct task_struct` 的内存布局和每个成员相对于结构体首地址（即传入 `__switch_to(prev，next)` 的 `a0`、`a1`）的字节偏移如下，**后面写汇编时直接查这张表就不会算错**：

```text
  偏移量 (bytes)   字段名称                  所属结构
  ───────────────  ────────────────────────  ───────────────
  0                state                     task_struct
  8                counter
  16               priority
  24               pid
  32               thread.ra                 thread_struct
  40               thread.sp
  48 ~ 136         thread.s[0] ~ thread.s[11]  (每项 8 字节，共 96 字节)
  144              thread.sepc
  152              thread.sstatus
  160              thread.sscratch
  168              pgd                       task_struct
```

#### Step 3：在 `task_init()` 中创建用户进程（阶段一：纯二进制版）

在 `arch/riscv/kernel/proc.c` 的 `task_init()` 中，需要做这几件事：
1. **给 `idle` 补全页表指针**：`idle->pgd = swapper_pg_dir;`（或者设为 `NULL` 后在 `__switch_to` 单独判空，但直接让 `idle->pgd = swapper_pg_dir` 更统一，切回 `idle` 时不会把 `satp` 写坏），且 `idle->thread.sscratch = 0;`。
2. **初始化 `task[1] ~ task[NR_TASKS - 1]`**：
   - `ra` 设为 `(uint64_t)__dummy`，`sp` 设为 `(uint64_t)task[i] + PGSIZE`（内核态栈顶）；
   - `sepc` 设为 `USER_START`（纯二进制从 0 地址第一条指令开始执行）；
   - `sstatus` 设为 `(1UL << 18)`：只开启 `SUM` 位（bit 18），让 `SPP`（bit 8）保持为 `0`（返回 U-Mode）；
   - `sscratch` 设为 `USER_END`（用户态栈顶虚拟地址）。
3. **建立进程私有页表 `pgd`**：
   - 调用 `alloc_page()` 分配 4KB 根页表（虽然马上要拷贝整页，仍建议 `memset` 确保干净），再 `memcpy(pgd，swapper_pg_dir，PGSIZE)` 把内核高半核映射整体复制过来；
   - **映射用户代码与数据（纯二进制）**：计算大小 `sz = (uint64_t)_eramdisk - (uint64_t)_sramdisk`，向上取整得到页数 `nrpages = PGROUNDUP(sz) / PGSIZE`，调用 `alloc_pages(nrpages)` 分配连续物理页并 `memcpy(uapp_mem，_sramdisk，sz)`，调用 `create_mapping(pgd，USER_START，(uint64_t)uapp_mem - PA2VA_OFFSET，sz，0x1f)`（`U|X|W|R|V`）；
   - **映射用户态栈**：调用 `alloc_page()` 分配 1 个空页面，**手动 `memset(u_stack，0，PGSIZE)`**，调用 `create_mapping(pgd，USER_END - PGSIZE，(uint64_t)u_stack - PA2VA_OFFSET，PGSIZE，0x17)`（`U|W|R|V`，不可执行）。

#### Step 4：更新 `__switch_to` 与 `__dummy`（打通内核到用户态的第一跳）

修改 `arch/riscv/kernel/entry.S`：
1. **`__switch_to(prev，next)` 扩展**：
   - 除了原本的 `ra，sp，s0~s11`（偏移 `32 ~ 136`），依次把当前硬件的 `sepc，sstatus，sscratch` 读出并存入 `prev` 的 `144(a0)，152(a0)，160(a0)`；
   - 从 `next` 的 `144(a1)，152(a1)，160(a1)` 恢复 `sepc，sstatus，sscratch`；
   - 读取 `next->pgd`（即 `ld t0，168(a1)`），注意这是**高半核虚拟地址**，必须先减去 `PA2VA_OFFSET`（`0xffffffdf80000000`）转成物理地址，右移 12 位得到 PPN，最高 4 位拼上 `8`（Sv39 模式），写入 `satp` 后紧跟 `sfence.vma zero，zero` 刷新 TLB。
2. **`__dummy` 极简改造**：
   之前 Lab 2/3 是 `la t0，dummy; csrw sepc，t0; sret`。现在因为 `sepc`、`sstatus`、`sscratch`、`satp` 都已经在 `__switch_to` 里加载成新进程的初始值了，`__dummy` 只需做一件事——**把栈切换成用户态栈**，然后 `sret`！
   ```asm
   __dummy:
       csrrw sp，sscratch，sp  # 交换后：sp = USER_END(用户栈)，sscratch = KERN_STACK(内核栈)
       sret                    # 降权为 U-Mode，PC 跳转到 sepc (USER_START / e_entry)
   ```
   **走一遍首次调度链条**：`start_kernel()` 调 `schedule()` $\rightarrow$ `switch_to(task[next])` $\rightarrow$ `__switch_to` 载入新进程页表、`sepc`、`sstatus`、`sscratch` 和 `ra=__dummy` $\rightarrow$ `__switch_to` 的 `ret` 跳进 `__dummy` $\rightarrow$ `csrrw sp，sscratch，sp` 切换双栈 $\rightarrow$ `sret` 瞬间降级到 U-Mode 开始执行第一条用户指令！

#### Step 5：重写 `_traps`（双栈进出 + 完整 `pt_regs` 现场）

对照“核心机制 3 与 4”理顺 `entry.S` 里 `_traps` 的完整执行顺序：

1. **入口双栈探测与切换**：
   - `csrrw t0，sscratch，t0` 判断原 `sscratch` 是否为 0；
   - `beqz t0，from_kern`：如果原本是 0（来自 S-Mode 内核），再 `csrrw t0，sscratch，t0` 换回来，`addi sp，sp，-272` 分配帧，先存一个原始内核 `sp` 副本（`addi t0，sp，272; sd t0，16(sp)` 或分配前暂存）准备保存；
   - `from_user`（来自 U-Mode）：把 `t0` 和 `sscratch` 换回来，`csrrw sp，sscratch，sp` 正式拿到内核栈 `sp`，`addi sp，sp，-272` 分配帧，把此时藏在 `sscratch` 里的用户态 `sp` 经由 `t0` 存进 `16(sp)`，最后 `csrw sscratch，zero` 清零 `sscratch`。
2. **保存上下文并调用 `trap_handler`**：
   - 把 `x1，x3~x31`（注意不要覆盖刚才用来存用户 `sp` 之前的 `t0` 原值！安全顺序是：进入 `from_user` 分配 `sp` 栈帧后，立刻先把**原始 `t0`** 存进 `40(sp)`，再自由拿 `t0` 当中转寄存器读取 `sscratch`、`sepc`、`sstatus` 存进栈帧）、`sepc`（`256(sp)`）、`sstatus`（`264(sp)`）全部落栈；
   - 准备 3 个 C 参数：`csrr a0，scause`、`csrr a1，sepc`、`mv a2，sp`，执行 `call trap_handler`。
3. **退出恢复与 `SPP` 判别**：
   - 先从 `256(sp)` 恢复 `sepc`，从 `264(sp)` 恢复 `sstatus`（留在某个寄存器如 `t0` 同时检查第 8 位 `SPP`：`andi t1，t0，0x100`）；
   - 如果 `t1 == 0`（`SPP == 0`，说明要**返回用户态**）：先算出内核栈顶 `addi t0，sp，272`，执行 `csrw sscratch，t0` 把内核栈寄存在 `sscratch`；如果是内核态返回则跳过这步，保持 `sscratch == 0`；
   - 恢复 `x1，x3~x31`（包括可能已经被 `sys_getpid` 或 `sys_write` 修改过的 `x10`/`a0`！）；
   - **最后一步恢复 `sp`**：`ld sp，16(sp)`（千万不能用 `addi sp，sp，272`，因为如果是返回用户态，需要恢复的是用户态的 `sp`！），然后 `sret`！

#### Step 6：实现系统调用 `syscall.c` / `syscall.h` 与更新 `trap_handler`

1. 在 `arch/riscv/include/trap.h`（或 `syscall.h`）中严格按照 `entry.S` 的偏移定义 `struct pt_regs`：
   ```c
   struct pt_regs {
       uint64_t x[32];    // x[0]..x[31]，其中 x[10]=a0，x[11]=a1，x[12]=a2，x[17]=a7
       uint64_t sepc;
       uint64_t sstatus;
   };
   ```
   用 `uint64_t x[32]` 比拆成 32 个单独成员简洁得多，而且 `x[10]` 就是 `a0`、`x[17]` 就是 `a7`，下标直接对应 `x0 ~ x31` 寄存器编号，一眼就能核对偏移 `8 * i`。
2. 在 `arch/riscv/include/syscall.h` 与 `arch/riscv/kernel/syscall.c` 实现两个系统调用：
   - `#define SYS_WRITE 64`，`#define SYS_GETPID 172`（注意区分内核态 `arch/riscv/include/syscall.h` 和用户态 `user/syscall.h`）；
   - `uint64_t sys_write(unsigned int fd，const char *buf，size_t count)`：当 `fd == 1` 时把用户态缓冲区 `buf` 的 `count` 个字符输出到控制台（注意 `user/printf.c` 第 293 行末尾加了 `'\0'` 且 `tail` 包含这个空字符，逐字符用 `printk("%c"，buf[i])` 或直接安全输出 `buf` 并返回实际写入的字符数 `count`）；
   - `uint64_t sys_getpid()`：直接返回 `current->pid`。
3. 更新 `arch/riscv/kernel/trap.c` 中的 `trap_handler(uint64_t scause，uint64_t sepc，struct pt_regs *regs)`：
   - 当 `(scause >> 63) == 0` 且 `(scause & 0xff) == 8`（`Environment call from U-mode`）时：
     - 读取系统调用号 `regs->x[17]`（`a7`）；
     - 若为 `SYS_WRITE`，调用 `sys_write((unsigned int)regs->x[10]，(const char *)regs->x[11]，(size_t)regs->x[12])`，返回值写回 `regs->x[10]`；
     - 若为 `SYS_GETPID`，调用 `sys_getpid()`，返回值写回 `regs->x[10]`；
     - **切记执行 `regs->sepc += 4;`**（让 `entry.S` 退出时从 `pt_regs` 恢复的 `sepc` 指向 `ecall` 的下一条指令）。

#### Step 7：调整时钟中断并验证阶段一（纯二进制 `uapp.bin`）

1. 修改 `arch/riscv/kernel/head.S`：将开启全局中断 `csrs sstatus，t0`（`sstatus.SIE = 1`）的 3 行代码注释掉；
2. 修改 `init/main.c`：
   - 删除/注释掉 `csr_write(sscratch，0x12345678);`（以及读出打印），确保内核态 `sscratch` 始终为 `0`；
   - 在 `test()` 之前显式调用 `schedule();`，让操作系统启动完立即切入优先级最高的用户进程运行，不再空等第一个时钟中断。
3. 执行 `make clean && make run`，确认看到 4 个用户态进程交替抢占，连续打印 `[U-MODE] pid：x，sp is 0000003fffffffe0，this is print No.y`，且各自 `counter` 独立递增不串台！

#### Step 8：升级到阶段二（ELF 解析与按 Segment 加载）

阶段一验证无误后，正式切回完整 ELF 流程：

1. 修改 `user/uapp.S`：将 `.incbin "uapp.bin"` 改为 `.incbin "uapp"`（这样嵌入内核的是完整 ELF64 可执行文件，包含 `Elf64_Ehdr` 文件头与多个 `Elf64_Phdr` 程序头）。
2. 在 `proc.c` 中编写 `load_program(struct task_struct *task)` 并在 `task_init()` 中替换阶段一的 `uapp.bin` 拷贝映射逻辑。核心难点是**处理未按页对齐的段虚拟地址 `p_vaddr` 以及 `.bss` 尾部清零**，看图就懂：

```text
  物理分配区间（从 alloc_va 开始，共 N 页，按 4KB 对齐）
  ┌────────────┬─────────────────────────────┬───────────────┬────────────┐
  │ 0 填充空隙  │ 拷贝文件数据 (p_filesz)      │ 清零 .bss      │ 页尾剩余    │
  │ offset 字节 │ 从 _sramdisk + p_offset 复制 │ msz - fsz     │ 留空/清零   │
  └────────────┴─────────────────────────────┴───────────────┴────────────┘
  ▲            ▲                             ▲               ▲            ▲
  PGROUNDDOWN  p_vaddr                       + p_filesz      + p_memsz    PGROUNDUP
  (p_vaddr)                                                               (p_vaddr+p_memsz)
```

实现 `load_program` 的关键公式一步不差：
1. 读取文件头：`Elf64_Ehdr *ehdr = (Elf64_Ehdr *)_sramdisk;`
2. 定位程序头表：`Elf64_Phdr *phdrs = (Elf64_Phdr *)(_sramdisk + ehdr->e_phoff);`
3. 遍历 `i = 0 .。ehdr->e_phnum - 1`，仅处理 `phdr->p_type == PT_LOAD` 的段：
   - **计算页内偏移**：`uint64_t offset = phdr->p_vaddr & (PGSIZE - 1);`（对应图里开头的空白偏移，比如 `0x100e8` 的 `offset = 0xe8`）；
   - **计算总页数**：从 `PGROUNDDOWN(phdr->p_vaddr)` 到 `PGROUNDUP(phdr->p_vaddr + phdr->p_memsz)` 的页数：`uint64_t nrpages = (PGROUNDUP(phdr->p_vaddr + phdr->p_memsz) - PGROUNDDOWN(phdr->p_vaddr)) / PGSIZE;`
   - **分配并整段清零**（一举解决头部空隙和尾部 `.bss` 清零）：`void *seg_mem = alloc_pages(nrpages); memset(seg_mem，0，nrpages * PGSIZE);`
   - **精确拷贝文件数据**：`memcpy((char *)seg_mem + offset，_sramdisk + phdr->p_offset，phdr->p_filesz);`（切记把目的地址跳过 `offset`，否则入口地址 `0x100e8` 处的指令会被写偏到 `0x10000`！）；
   - **转换权限位并建映射**：
     ```c
     uint64_t perm = (1 << 4) | 0x1; // U | V
     if (phdr->p_flags & PF_R) perm |= (1 << 1);
     if (phdr->p_flags & PF_W) perm |= (1 << 2);
     if (phdr->p_flags & PF_X) perm |= (1 << 3);
     create_mapping(task->pgd，PGROUNDDOWN(phdr->p_vaddr)，(uint64_t)seg_mem - PA2VA_OFFSET，nrpages * PGSIZE，perm);
     ```
4. **更新入口地址**：`task->thread.sepc = ehdr->e_entry;`（不再是 `USER_START`，例如在 `readelf` 里会是 `0x100e8` 附近）。
5. 再次 `make clean && make run`，确认 ELF 模式下同样正常运行且 4 个进程各打各的。

---

### 四、 5 道思考题核心要点速览

1. **我们在实验中使用的用户态线程和内核态线程的对应关系是怎样的？**
   **一对一（1:1）模型**。本实验在 `task_init` 中创建的每一个用户态进程 `task[i]`（$i = 1..4$）都在内核中一一对应唯一一个 `task_struct` 调度实体和唯一一个 4KB 内核态栈；当该用户进程执行系统调用或被中断陷入内核时，便直接在它自己对应的这个内核执行流和内核栈上运行，由内核调度器统一按 `task_struct` 调度。
2. **系统调用返回为什么不能直接修改寄存器？**
   因为在 `_traps` 进入内核调用 C 函数 `trap_handler` 之前，汇编已经将用户态的所有通用寄存器保存到了内核栈顶的 `pt_regs` 结构体中，而返回用户态前 `_traps` 结尾会从 `pt_regs` 把所有通用寄存器重新 `ld` 加载回 CPU。如果直接在 C 代码（或内联汇编）里改物理寄存器 `a0`，一是在后续 C 函数执行和返回过程中随时会被编译器破坏，二是退回汇编后会被 `ld x10，80(sp)` 原样覆盖。因此必须直接修改 `regs` 中保存的 `a0` 备份，等退出恢复现场时自然写入物理寄存器 `a0`。
3. **针对系统调用，为什么要手动将 `sepc + 4`？**
   RISC-V 中执行 `ecall` 触发的是**同步异常（Exception）**而非异步中断。硬件发生异常时，默认把“引发异常的那条指令本身的地址”（即 `ecall` 的 PC）存入 `sepc`，以便操作系统在修复缺页等问题后可以原地重试这条指令；但系统调用的目的恰恰是“执行完本次服务后继续往下跑”，而一条标准的 `ecall` 指令占 4 字节，因此必须由内核软件手动将保存的 `sepc` 加 4 跳过 `ecall`，否则 `sret` 后会再次执行同一条 `ecall` 陷入无限系统调用死循环。
4. **为什么 Phdr 中 `p_filesz` 和 `p_memsz` 是不一样大的，它们分别表示什么？**
   `p_filesz` 表示该 Segment 在磁盘 ELF 文件中实际占用存储空间的字节数；`p_memsz` 表示该 Segment 加载到虚拟内存运行时总共需要占据的字节数。两者通常满足 `p_memsz >= p_filesz`，多出来的那部分空间 `[p_vaddr + p_filesz，p_vaddr + p_memsz)` 正好对应程序中的 **`.bss` 节（未初始化或初值为 0 的全局/静态变量）**。这些变量在运行前全部是 0，编译器没必要在磁盘 ELF 文件里存一堆占地方的 `0`，只需在文件头里记下更大的 `p_memsz`，由加载器在运行时开辟足够内存并把多出的部分统一清零即可。
5. **为什么多个进程的栈虚拟地址可以相同？用户态程序有没有方法知道栈所在的物理地址？**
   - **第一问**：因为每个进程都拥有自己**独立的页表 `pgd`**，MMU 在做虚拟地址到物理地址转换时查的是各自不同的三级页表。虽然不同进程的栈虚拟地址都映射在 `[USER_END - PGSIZE，USER_END)`（例如 `sp` 都是 `0x3fffffffe0`），但它们私有页表末级 PTE 指向的物理页帧号 PPN 各自来自不同的 `alloc_page()` 调用，互不重叠，因此既不会冲突又能让所有程序采用完全统一的内存布局。
   - **第二问**：**正常运行的 U-Mode 用户态程序无法直接得知栈所在的物理地址**。因为页表全部存放在只有 S-Mode 才能访问的高半核内核空间（`PTE[U] = 0`），用户态既不能读取 `satp` 等特权 CSR（否则触发非法指令异常），也无法越权读取内核页表；它只能看到虚拟地址 `sp`，地址翻译对用户程序完全透明。

---

### 五、 实验验收（Checkoff）5 大 GDB 考核点直击与实操秘籍

正式实验开始后，验收通常会从下面 5 个实操中抽题现场用 GDB 演示，提前把每个动作的原理和命令记熟：

#### 考核点 1：通过 `_sramdisk` 和 `_eramdisk` 定位内核中的 ELF 二进制并读取 ELF Header

- **原理**：`_sramdisk` 是内嵌在内核 `.data` 段里的 ELF 文件首字节地址，恰好就是 `Elf64_Ehdr` 结构体起点（前 4 字节魔数固定为 `0x7f，'E'，'L'，'F'`）。
- **GDB 实操**：
  ```gdb
  (gdb) b load_program
  (gdb) c
  (gdb) p/x &_sramdisk
  (gdb) p/x &_eramdisk
  (gdb) x/16xb &_sramdisk
  (gdb) p/x *(Elf64_Ehdr *)&_sramdisk
  ```
  把输出里的 `e_ident`（前 4 字节 `7f 45 4c 46`）、`e_entry`、`e_phoff`、`e_phnum` 指给助教看，并与 `readelf -h user/uapp` 的输出一一印证。

#### 考核点 2：建立用户态虚拟内存映射后，对比 ELF `.text` 原始字节与用户进程代码区二进制内容

- **原理**：先用 `readelf -S user/uapp` 查出 `.text` 节在 ELF 文件里的偏移 `Off` 和加载虚拟地址 `Address`；内核通过 `load_program` 拷贝并映射后，在切换页表完成（或已经停在用户态/刚进系统调用）时，分别检查内核里 ELF 原始位置 `_sramdisk + Off` 和用户空间虚拟地址 `Address` 处的机器码，两边应当一字不差。
- **GDB 实操**：假设 `readelf -S user/uapp` 显示 `.text` 在 `Address = 0x100e8`、`Off = 0xe8`（也可以直接看 `Elf64_Phdr` 的 `p_vaddr` 与 `p_offset`）：
  ```gdb
  # 前提：当前 satp 已经切换到某个用户进程的 pgd（例如断点打在 __dummy 的 sret 处或 trap_handler 处）
  (gdb) x/8xw ((char *)&_sramdisk + 0xe8)
  (gdb) x/8xw 0x100e8
  ```
  两行输出打印出来的 16 进制机器码完全一致，证明 ELF 加载与用户态三级页表映射完全正确！

#### 考核点 3：将 `sstatus.SUM` 清零，拦截访存异常并结合汇编解释原因

- **原理**：`sys_write` 需要从内核态（S-Mode）去读用户传过来的 `buf` 字符串（该地址位于 `PTE[U] = 1` 的用户页）。如果我们在 `task_init()` 初始化 `sstatus` 时故意把 `SUM` 位（`1 << 18`）去掉（即 `sstatus = 0`），当用户态调用 `printf` $\rightarrow$ `ecall` $\rightarrow$ `sys_write` 读取 `buf` 时，硬件发现处于 S-Mode 却在访问 `U=1` 页面且 `SUM=0`，立刻触发 **`scause = 13`（Load Page Fault）**！
- **GDB 验证与解释**：
  1. 在 `task_init()` 中把 `task[i]->thread.sstatus` 临时改成 `0`（清零 `SUM`），重新编译后在 `trap_handler` 打断点并 `c`；
  2. 第一次进 `trap_handler` 是 `scause = 8`（`ecall`），继续 `c`，很快会拦截到 `scause = 13`（`0xd`）：
     ```gdb
     (gdb) p/x scause
     (gdb) p/x sepc
     (gdb) x/5i sepc
     (gdb) i r sstatus
     ```
  3. 结合反汇编指给助教看：`sepc` 正指向 `sys_write` 中通过指针解引用读取用户缓冲区（`lb`/`lbu` 指令）的那一条指令，同时查看目的源地址寄存器（位于 `0x1xxxx` 用户地址空间，属于 `U=1` 页）与 `sstatus` 的 bit 18（`SUM=0`），清楚说明“S-Mode 关闭 `SUM` 后被硬件禁止访问用户态页表项对应的内存，因此触发 Load Page Fault”。

#### 考核点 4：去掉 `sepc += 4`，记录返回时的 `pc`、`sepc` 与后续现象并解释原因

- **原理**：在 `trap_handler` 处理完系统调用后临时注释掉 `regs->sepc += 4;`，执行到 `_traps` 末尾的 `sret` 时，观察 `sret` 后硬件把 PC 恢复成 `sepc`。
- **GDB 验证与解释**：
  1. 在 `_traps` 末尾的 `sret` 处打断点运行；
  2. `sret` 执行前：
     ```gdb
     (gdb) i r pc sepc
     (gdb) x/2i $sepc
     ```
     可以看到 `$sepc` 正指着用户程序里的 `ecall` 指令（比如 `getpid()` 里的 `ecall`）；
  3. 单步 `si` 穿过 `sret`：
     ```gdb
     (gdb) si
     (gdb) i r pc sepc
     ```
     会发现 `$pc` 跳到了刚才的 `$sepc` 地址，正对着还是那条 `ecall` 指令！接下来一旦继续运行，CPU 立刻再次执行这条 `ecall`，重新触发 `scause = 8` 回到内核 `sys_getpid`，**无限循环重复同一个系统调用**，程序永远走不到 `ecall` 后面的 `printf`（若被中断的是 `SYS_WRITE`，则会发现串口一直在疯狂刷同一个重复输出或者卡死在系统调用里）。

#### 考核点 5：分别在用户态 `ecall` 和内核 `syscall` 打断点，观察寄存器与传入参数的对应关系

- **原理**：先通过反汇编 `user/uapp.elf` 或 `user/uapp.asm` 找出 `printf` 里 `SYS_WRITE` 那条 `ecall` 的准确虚拟地址（假设反汇编看到的地址是 `0x11124`）。注意：**不要提前在未建映射前随便下硬件断点，最好等进一次内核或切到用户页表后再 `b *0x11124`（或直接在未开启虚拟内存后用硬件断点 `hb *0x11124`）**，然后同时在内核 `trap_handler` / `sys_write` 下断点。
- **GDB 实操**：
  ```gdb
  # 1。先查看 user/uapp.asm 找到 printf 里 SYS_WRITE 的 ecall 地址（例如 0x11124）
  (gdb) b *0x11124
  (gdb) b sys_write
  (gdb) c
  ```
  - 当停在用户态 `ecall` 处时，查看发起调用瞬间的通用寄存器：
    ```gdb
    (gdb) i r a7 a0 a1 a2
    (gdb) x/s $a1
    ```
    记下 `a7 = 64`（`0x40`）、`a0 = 1`（`fd`）、`a1 = buf 地址`、`a2 = count`；
  - 继续 `c`，停在内核态 `sys_write` 时：
    ```gdb
    (gdb) p/x fd
    (gdb) p/x buf
    (gdb) p/x count
    (gdb) x/s buf
    ```
    对照输出：用户态 `a0，a1，a2` 的数值先被 `_traps` 原封不动保存到内核栈 `pt_regs` 的 `x[10]，x[11]，x[12]`，再由 `trap_handler` 取出作为参数精确传给了 `sys_write(fd，buf，count)`，两边完全一致，完整串起从用户态汇编到内核态 C 处理函数的系统调用全链路！

