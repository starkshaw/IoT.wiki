原文作者：Intel  
中文翻译：Stark Shaw

本向导包含：创建、编译、调试运行在 Intel Edison 开发板上的使用 MCU SDK 创建的以通用微控制器 (MCU) 为核心的程序。MCU SDK 是基于 Eclipse 的一套软件开发包，为 Windows, Mac OS X 与 Linux 均提供支持。注意：请勿将此软件与 Eclipse SDK for the Intel Atom processor 混淆。MCU中包含的组件有：
- 设置环境变量、下载机器码与监控 MCU 设备等的脚本与工具；
- 关于 MCU API 的文档，注意：MCU API 不可以与 Intel Atom 处理器的 API 相混淆；
- 为 MCU SDK 设计的启动器（同时也应用更新）；
- Cygwin - Windows 下可运行 Linux 脚本的环境。

通用微控制器（MCU，下同）包含一个主 CPU 与 MCU 本身。MCU 为开发者提供简单与实时的外围设备控制能力，包含 GPIO, UART 以及 I²C 界面。对于 Intel Edison 而言，主 CPU 是一个运行 Linux 的 Intel Atom 处理器，而 MCU 是一个运行 Viper 的 Minute Intel 架构的 CPU，同时风河 (Wind River) 实时操作系统提供了基本的操作系统功能支持，包含进程管理、内存管理、中断调度，等等。

MCU 应用程序以稍高于 Viper 内核的级别运行，并且独立地控制着与 MCU 链接的外围设备。例如控制 GPIO 端口，控制与接受传感器数据，与主 CPU 通信等。同时在需要的情况下，MCU 可以关闭 CPU 同时保持 MCU 唤醒状态以节约电力。

MCU 驱动提供了 IPC 协议——支持开发者下载 MCU 应用程序至开发板。

<img src="https://software.intel.com/sites/default/files/did_feeds_images/4335AAD2-4104-48BC-8F26-127EB1102AF8/4335AAD2-4104-48BC-8F26-127EB1102AF8-imageId=78a88837-3b20-4f47-9cb5-0e56f795102e.png">

##MCU 子系统##
MCU 子系统包含了一块低耗电的 Minute Intel 架构的基于 486 的 CPU 系统，同时具有 Intel 奔腾架构的兼容性，I/O (IPC, I²C, GPIO, HSU, DMA) 以及 SRAM。MCU 子系统包含：
- Minute Intel 架构的基于 486 的 CPU 系统，同时与 Intel 奔腾架构兼容；
- 当处于完全活动 D0 设备状态时 CPU 频率为 100 MHz, 当处于 S0ix “活动空闲”休眠状态时 CPU 频率降至 38.4 MHz；
- SRAM: 192 KB SRAM 分别分配给代码以及数据；
- IPC: MCU 提供了一套 IPC 机制以供子系统控制 MCU 及 Intel 架构核心之间的基于进程的通信；