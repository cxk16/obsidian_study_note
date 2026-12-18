
# STM32 从零搭建开发环境（macOS 版）

> 以 STM32F103C8T6 最小系统板为例 · 新手入门教程
> 基于一次真实的从安装到编译通过的完整过程整理
> 第 2 版 · 增补工具链分工定位、CubeMX 生成机制、VSCode 完整配置与环境自检清单

## 0.1 STM32 开发不是"一个软件"

**不是工具变多了，是 Keil 把一堆工具塞进了一个壳里。**

打开 Windows 上的 `C:\Keil_v5\ARM` 目录看一眼，里面躺着 ARMCC 编译器、ST-Link 驱动、Flash 下载算法、调试器前端——四件东西一件没少。只是 Keil 用 `uVision.exe` 当门面，让它们看起来是一个软件。

而 macOS 上没有这个门面，于是它们以本来面目摊在你面前。

## 0.2 

| 类别 | 工具 | 能不能省 |
|------|------|----------|
| 必须 1：编译器 | arm-none-eabi-gcc | 不能省 |
| 必须 2：烧录程序 | openocd / st-flash / STM32CubeProgrammer | 不能省 |
| 可选：代码生成 | STM32CubeMX | 能，手写寄存器也行 |
| 可选：编辑器 | VSCode | 能，vim 也行 |
| 可选：调试 | GDB + OpenOCD | 能，不调试就只烧不调 |
| 可选：串口 | CH340 + picocom | 能，不看 printf 也行 |

## 0.3 四层工具链总览

| 环节 | Windows | macOS |
|------|---------|-------|
| 1 配置/生成代码 | STM32CubeMX | STM32CubeMX |
| 2 编译 | Keil MDK-ARM（需另装） | arm-none-eabi-gcc |
| 3 下载烧录 | ST-Link Utility / CubeProgrammer | STM32CubeProgrammer / openocd |
| 4 调试 | Keil 内置调试器 | GDB + OpenOCD |

硬件还需要两样：

- **ST-Link V2**：SWD 下载 + 调试，必备
- **USB-TTL 串口模块（CH340）**：串口打印，强烈建议
---

# 第 1 章 一个 .c 文件如何变成 Flash 里的机器码
## 1.1 全流程

```
main.c  --(1) 编译-->  main.o  --(2) 链接-->  firmware.elf  --(3) 转换-->  .hex/.bin
                                                                     |
                                                       (4) 通过 SWD 写进 Flash
                                                                     v
                                                        芯片 0x08000000 起
```

## 1.2 第一步：编译（gcc 做的事）

`arm-none-eabi-gcc -c main.c` 把 C 翻译成 Cortex-M3 的 Thumb 指令，得到 `.o` 目标文件。

此时它还**不知道代码要放在哪个地址**——`.o` 里的地址全是 0 或待定的占位符。

## 1.3 第二步：链接（gcc 调用的 ld 做的事）

把所有 `.o` 加库文件拼起来，并按**链接脚本（.ld 文件）**决定每一段放在哪：

| 内容 | 地址 | 大小（C8T6） |
|------|------|--------------|
| 代码 + 常量（.text / .rodata） | 0x08000000 起 | Flash 64KB |
| 已初始化全局变量（.data） | 0x20000000 起 | SRAM 20KB |
| 未初始化变量（.bss） | SRAM 剩余 | — |
| 栈顶（MSP 初值） | 0x20005000 | — |

这就是为什么 C8T6 的变量不能开太大：**全局数组超过 20KB，链接直接报 `region RAM overflowed`**。

在 Keil 里，这个 `.ld` 文件对应的叫 `.sct`（Scatter 分散加载文件），它默默帮你生成了，所以你从没注意过。

## 1.4 第三步：转换（objcopy 做的事）

`.elf` 带调试符号，体积大。烧录用两种格式：

- **`.hex`**：Intel HEX，文本格式，每行带地址校验，能跳空烧
- **`.bin`**：纯二进制，烧录时必须从固定地址开始

三者内容一样，格式不同。

## 1.5 第四步：烧录（OpenOCD 做的事）

这一步 gcc 完全不管。

**ST-Link 只是硬件桥**，它只懂 **SWD 协议**——两根线 SWDIO / SWCLK 上跑的一套时序。

必须有软件把"烧这个文件"翻译成 SWD 时序：

```
VSCode --命令--> OpenOCD --SWD 时序--> ST-Link 硬件 --电平--> 芯片 Flash
```

## 1.6 调试（额外一层，可选）

调试需要双向通信：设断点、读内存、单步。架构是：

```
VSCode(Cortex-Debug) --GDB 协议--> GDB --Unix Socket--> OpenOCD --SWD--> ST-Link --> 芯片
```

**OpenOCD 同时扮演两个角色：烧录器 + GDB 服务器。** 

## 1.7 Keil 的两件事

### 启动文件 startup_stm32f103xb.s

芯片上电不直接进 main。它先执行 `Reset_Handler`，顺序是：

1. 设栈顶
2. 从 Flash 把 `.data` 初值拷到 RAM
3. 把 `.bss` 清零
4. 调 `SystemInit()`
5. 才 `bl main`

### 中断向量表

表的前两项加后面几十项：第 1 项 MSP 初值，第 2 项 Reset_Handler，接着 NMI、HardFault，然后才是你配的 `USART1_IRQHandler` 等等。

**名字必须一字不差**，否则中断会掉进默认死循环 `Default_Handler`——程序看着"卡死"，其实是在无限循环里打转。这是新手第一大悬案。

## 1.8 五个工具的分工定位

**先想清楚每个工具在哪一层，出问题才能定位。**

| 工具 | 层级 | 管什么 | 一句话 |
|------|------|--------|--------|
| STM32CubeMX | 设计层 | 配置硬件 + 生成工程骨架 | 出图纸 |
| VSCode | 编辑层 | 你敲字 | 写装修方案 |
| arm-none-eabi-gcc | 构建层 | C 变机器码、按 .ld 排版 | 施工队，按图盖房 |
| OpenOCD | 服务层 | 烧录 + 调试的协议翻译 | 司机，懂路怎么走 |
| ST-Link | 物理层 | USB 转 SWD 电平 | 车，只管跑 |
| CH340 | 观测层 | 串口收发 | 装个监控看里面 |

*CubeMX 出图纸，VSCode 写字，gcc 施工，OpenOCD 指挥，ST-Link 跑腿。*

### 两个必须纠正的直觉

**误解一：以为 CubeMX 只是"配置"。**

它点 GENERATE CODE 时干了两件事：

| 干了什么 | 产物 |
|----------|------|
| 配置硬件 | 引脚复用、时钟树、外设开关（存在 .ioc 里） |
| 生成代码骨架 | main.c 里的 MX_GPIO_Init()、启动文件 .s、中断向量表、链接脚本 .ld、Makefile、整套 HAL 库 |

第二件事才是关键——没有它，你的 make 根本无从谈起。所以它不只是"配置"，还是"建房子"。

**误解二：以为 ST-Link 负责"烧写"。**

ST-Link 自己不知道什么叫烧写。它内部就是一个 USB 转 SWD 的芯片，你给它什么时序，它就往两根线上输出什么电平，完全不懂"Flash 编程"这件事。

真正懂的是 OpenOCD：它知道 STM32F1 的 Flash 要按什么顺序解锁、擦除、写入、校验，然后把这一整套动作翻译成一串 SWD 电平脉冲交给 ST-Link 发出去。

```
VSCode 里写代码
    |
    v
make / gcc  --> 生成 Blink.elf            编译：代码变机器码
    |
    v
OpenOCD --> 把"烧这个文件"翻译成 SWD 时序   真正执行烧写的软件
    |
    v
ST-Link --> 把时序变成 SWDIO/SWCLK 高低电平  纯硬件搬运工
    |
    v
芯片 Flash（0x08000000 起）                 最终落点
```

这也解释了两件事：

- 为什么 openocd 命令里要写 `-f target/stm32f1x.cfg`：OpenOCD 得先知道"这型号的 Flash 怎么擦怎么写"
- 为什么同一个 ST-Link 在 Keil 里能烧、在命令行里不装 OpenOCD 就烧不了：缺的不是硬件，是那个"懂协议"的软件

### 报错归位表

遇到任何报错，先判断它属于哪一层，再排查：

| 报错特征 | 哪一层出问题 |
|----------|--------------|
| undefined reference to xxx | 构建层（gcc / 链接） |
| region RAM overflowed | 构建层（.ld 排版） |
| Error: open failed / 找不到 ST-Link | 物理层（线、驱动、转接头） |
| Error: init mode failed | 物理层 / 服务层（复位方式、SWD 被关） |
| 烧录成功但灯不闪 | 应用层（代码逻辑） |
| 编译通过但 CubeMX 里改的引脚没生效 | 忘了点 GENERATE CODE |

先归位，再排查，比盲目试错快十倍。
# 第 2 章 工具清单与安装（macOS）

## 2.1 先纠正一个关键误解

**VSCode 里那个 gcc 编不了 STM32。**

mac 上的 `gcc` 其实是 Apple 的 clang，只会生成 macOS 的 arm64/x86 可执行文件，里面是系统调用、动态链接那一套。

STM32F103C8T6 是 ARM Cortex-M3 裸机，没有操作系统、没有文件系统、内存只有 20KB，它根本看不懂 macOS 的程序。

需要的是**交叉编译器**：`arm-none-eabi-gcc`。名字就是它的说明书：

| 片段 | 含义 |
|------|------|
| arm | 目标 CPU 架构是 ARM |
| none | 没有操作系统（bare-metal 裸机） |
| eabi | Embedded ABI，嵌入式二进制接口规范 |
| gcc | 编译器驱动 |

对比：`arm-linux-gnueabihf-gcc` 编的是带 Linux 的 ARM 程序（树莓派用），`arm-none-eabi-gcc` 编的是"上电就跑 main"的裸机程序。

**VSCode 本身也只是编辑器，一个编译器都不带。** C/C++ 扩展只提供语法高亮、跳转、补全，不负责编译。

## 2.2 安装命令

```bash
# 1 交叉编译器（只装一个）
brew install --cask gcc-arm-embedded

# 2 烧录 + 调试服务
brew install openocd
brew install stlink

# 3 构建工具
brew install cmake ninja

# 4 串口（配合 CH340）
brew install picocom

# 5 VSCode 与扩展
brew install --cask visual-studio-code
code --install-extension ms-vscode.cpptools
code --install-extension marus25.cortex-debug
```

## 2.3 四条验收命令

全部有输出，环境才算成立：

```bash
arm-none-eabi-gcc --version    # 应显示 arm-none-eabi-gcc 13.x
openocd --version              # 应显示 Open On-Chip Debugger 0.12.x
st-info --probe                # 接上 ST-Link 后应打印 STM32F103C8, 64KB
picocom --help
```

`st-info --probe` 能读出芯片型号和 64KB Flash，说明 ST-Link 驱动、USB、接线、供电全部正常。这比"灯亮了"严谨——灯亮可能是程序早就烧在里面的。

接上后验证（不用开 CubeMX）：

```bash
system_profiler SPUSBDataType | grep -A5 -i "stlink"
```

---

# 第 3 章 STM32CubeMX：安装与配置

## 3.1 关于"汉化"：官方没有中文

STM32CubeMX **没有官方中文界面**。打开软件看 `Help` 菜单就会发现，里面只有 Help / About / Docs & Resources / Tutorial Videos / Refresh Data / User Preferences / Check for Updates / Manage embedded software packages / Connection & Updates，**没有任何语言选项**。

**正确做法：配一个截图翻译工具。** 装 Bob 或有道翻译，把"截图翻译"绑到快捷键，看到不懂的面板框选翻译，不改动软件本体。

而且汉化反而有害：B 站教程、官方文档、社区提问全用英文菜单名，汉化后按教程找不到按钮。

## 3.2 固件包：版本必须匹配

固件包（Firmware Package）包含 HAL 库和芯片头文件，**不装它 CubeMX 生成不了代码**。

在 `Help > Manage embedded software packages` 里能看到多个版本。以 CubeMX 6.10 为例：

| F1 固件包版本 | 发布年份 | 与 CubeMX 6.10 |
|---------------|----------|----------------|
| 1.8.7 | 2025 | 比 CubeMX 新，可能提示 package requires newer CubeMX |
| 1.8.6 | 2024 | 可用，需验证 |
| **1.8.5** | **2023** | **与 6.10 同期，官方配对，最稳** |

**选与 CubeMX 版本同期或稍旧的包**。CubeMX 会检查包要求的"最低 CubeMX 版本"，包太新会出现生成代码失败、选项灰色等问题。

对 F103C8T6 来说，这几个版本在 HAL 层没有任何会用到的差异。

## 3.3 为什么点 Refresh 会卡住

点 `Refresh` 后弹出 `Check Firmware & Software` 进度框，卡在：

- Check index file cubemx.pidx
- Check Pack Releases for X-CUBE-ALGOBUILD

**这不是报错，是它在联网拉取 ST 服务器的索引文件**（几 MB），国内直连速度只有几十 KB/s，卡十几分钟甚至超时都正常。

`OK` 灰色是因为还没跑完。

**处理方式**：

1. 直接点 `Cancel`。刷新失败不影响任何东西，已安装的包和工程都完好
2. 而且**不刷新也能装**：列表里已有的包直接勾选 Install 即可
3. 想彻底绕开慢速在线下载，用离线包：

```
浏览器打开 st.com 的 STM32CubeF1 页面 -> 下载 zip（约 160MB）
-> 回到 CubeMX 点 From Local -> 选 zip
```

装完的包在：`~/STM32Cube/Repository/`（macOS 路径）。

## 3.4 关掉自动检查更新

每次打开 CubeMX 都会偷偷联网检查，会卡 20 秒以上。两处都关：

- `Help > User Preferences`，取消勾选 `Check for updates on startup`
- `Help > Connection & Updates`，有梯子的话配 HTTP 代理

## 3.5 一个弹窗：STM32CubeMX Notification Service

安装完固件包后可能弹出这个，内容是"订阅邮件通知"。

点 **`Don't ask me again`**，对学习单片机没用，只会收一堆邮件。

## 3.6 CubeMX 的保存与退出

很多人第一次用 CubeMX 会懵：界面上找不到"保存代码"的按钮。因为它根本不是编辑器。

### 保存：Cmd + S

保存下来的只有 **`.ioc`** 这个文件——**它只存配置（引脚、时钟、外设开关、工程设置），不存代码**。

### 退出

| 操作 | 快捷键 |
|------|--------|
| 关闭当前窗口 | Cmd + W |
| 退出整个软件 | Cmd + Q |

有未保存修改时，会弹窗问 `Save` / `Don't Save` / `Cancel`。

### 必须建立的概念：保存不等于生成代码

这是新手最容易懵的地方：

| 你做了什么 | .ioc 配置 | 代码（main.c 等） |
|------------|-----------|-------------------|
| 改了引脚，按 Cmd+S | 已更新 | **没变** |
| 改了引脚，点 GENERATE CODE | 已更新 | 已更新 |
| 在 VSCode 里改 main.c 并 make | 无关 | 已更新 |

CubeMX 有两条独立的产线：

```
配置（.ioc）  --GENERATE CODE-->  代码（main.c / main.h ...）
     ^                                  ^
  Cmd+S 只保存这一半            需要显式点 GENERATE CODE 才更新
```

所以：**改了配置一定记得点右上角 GENERATE CODE**，否则回 VSCode 看代码会发现什么都没变，然后怀疑人生。

反过来也一样：你在 VSCode 里改代码，CubeMX 里看不出来，因为它不显示代码内容。

### 日常分工

```
CubeMX  ->  改引脚 / 开外设 / 配时钟  ->  Cmd+S  ->  GENERATE CODE  ->  关掉
VSCode  ->  写业务代码  ->  make  ->  烧录
```

**日常 95% 的时间都在 VSCode 里。** CubeMX 只在要加新外设（开串口、开定时器）时才打开一次，配完生成代码就走。它不是编辑器，别在里面找写代码的地方。

### 生成会不会覆盖我的代码

不会，只要遵守铁律：代码写在 `/* USER CODE BEGIN */` 和 `/* USER CODE END */` 之间。CubeMX 生成时只重写标记之外的部分。

---

# 第 4 章 建第一个工程：Blink

## 4.1 芯片选择

主界面点 `ACCESS TO MCU SELECTOR`，搜索框输入 `STM32F103C8`，列表里双击 `STM32F103C8Tx`，右上角 `Start Project`。

## 4.2 引脚配置（Pinout & Configuration）

| 位置 | 设置 | 为什么 |
|------|------|--------|
| System Core > SYS | `Debug` 选 **`Serial Wire`** | **最关键的一项**，见下方警告 |
| System Core > RCC | `HSE` 选 **`Crystal/Ceramic Resonator`** | 蓝板自带 8MHz 晶振，是达到 72MHz 的前提 |
| 芯片图上的 PC13 | 左键点击，选 `GPIO_Output` | 板载 LED 接在 PC13，低电平点亮 |
| System Core > GPIO，选中 PC13 | `User Label` 填 **`LED`** | 生成代码里就是 `LED_Pin` / `LED_GPIO_Port`，比 `GPIO_PIN_13` 好读一百倍 |

> **第一大坑**：如果 `SYS > Debug` 保持默认的 `No Debug`，生成的代码会把 PA13/PA14 当普通 GPIO，**SWD 引脚被关闭，ST-Link 从此连不上这块板子（俗称"锁死"或"砖了"）**。只能用串口 ISP 才能救回来，见第 8 章。

## 4.3 时钟配置（Clock Configuration）

在顶部 `HCLK (MHz)` 输入框填 `72`，回车，弹 `Auto Solve` 点 Yes。

正确结果为：

| 参数 | 值 | 上限 |
|------|-----|------|
| SYSCLK 系统主频 | 72 MHz | 72 |
| HCLK AHB 总线/内核 | 72 MHz | 72 |
| PCLK1 APB1 低速外设 | 36 MHz | 36 |
| PCLK2 APB2 高速外设 | 72 MHz | 72 |
| APB1 Timer | 72 MHz | — |

这组数意味着 `HSE 8MHz x 9 = 72MHz`。如果走内部 HSI，最多只能到 64MHz。

> **ADC 的坑**：如果 ADC Prescaler 是 /2 显示 36MHz，以后真正用 ADC 时必须改成 /6（12MHz）。F103 的 ADC 时钟上限是 **14MHz**，36MHz 会采出垃圾数据。点灯不受影响，先记着。

## 4.4 工程设置（Project Manager）

| 字段 | 填什么 |
|------|--------|
| Project Name | Blink（纯英文，无空格） |
| Project Location | **点右边 Browse 按钮选文件夹**，不要手打 |
| Toolchain / IDE | 装了交叉编译器选 Makefile |

切到 **Code Generator** 标签，勾选：

- 勾选 `Generate peripheral initialization as a pair of .c/.h files`
- 保持勾选 `Keep User Code when re-generating`（至关重要）

## 4.5 Project Location 报错速查

如果点 `GENERATE CODE` 报：

```
ERROR: Project location name can't be Empty or contain any of the following characters:
\ / : * " < > | &
```

说明这一栏空着，或者包含了非法字符。macOS 上三种常见原因：

1. **这一栏根本没填**（最常见）——CubeMX 不会自动填默认路径
2. 手打了 `~/Desktop/stm32`，但 CubeMX **不认识 `~`**（不会展开成 /Users/用户名）
3. 路径里带了 `&`、`"` 或中文

**修复**：先在 Finder 里建好文件夹，回到 CubeMX 点右边的 `Browse...` 选它。填完这一栏应显示 `/Users/xxx/stm32` 这样以 `/Users` 开头的完整路径。

**macOS 路径禁忌**：

| 避免 | 原因 |
|------|------|
| 中文路径（桌面、文档） | 编译报错、make 找不到文件 |
| 含空格的路径（Application Support） | Makefile 里空格是分隔符，必然出错 |
| 手打 `~` 或相对路径 | CubeMX 不展开 |
| 放在 iCloud 云盘里 | 文件同步占位符会导致编译器读到 0 字节文件 |

推荐：`/Users/你的用户名/stm32/Blink`

## 4.6 生成

点右上角蓝色大按钮 `GENERATE CODE`。它在任何标签页都可见。

生成成功会弹出：

```
The Code is successfully generated under :
/Users/xxx/stm32-cs/Blink
Project language : C
```

---

# 第 5 章 编译与验证

## 5.1 生成出来的目录结构

```
Blink/
  Blink.ioc           CubeMX 配置文件，双击打开 CubeMX
  Makefile            make 用的
  Core/
    Inc/              main.h、stm32f1xx_it.h 等
    Src/              main.c、stm32f1xx_it.c 等
  Drivers/            HAL 库和 CMSIS（不用动）
  build/              编译产物（.o/.elf/.hex）
```

`Core/Src` 是**硬盘上的文件夹**，不在 CubeMX 界面里——CubeMX 只看配置不显示代码。

打开方式：

```bash
cd /Users/你的用户名/stm32-cs/Blink
code .            # 用 VSCode 打开整个工程（推荐）
open Core/Src     # 或用 Finder 打开这个文件夹
```

## 5.2 路径写错的三种典型

本次实际踩过的坑：

| 错误 | 原因 |
|------|------|
| `cd /User/macbookair/...` | 少了个 s，应是 `/Users/` |
| `cd /Blink` | 多了斜杠。`/` 开头是绝对路径（从磁盘根目录找），不加是从当前位置找 |
| 两条命令粘成一行，如 `xxx \n head -2 ...` | 大部分终端下多行粘贴的换行不会触发执行，会被当空格拼成一条命令 |

**规则**：`/` 开头 = 绝对路径，不加 = 相对路径。

**技巧**：

- 打完 `cd Bl` 按 `Tab` 自动补全
- 在 Finder 里把文件夹拖进终端窗口，自动补全路径
- **超过一行的命令，逐条粘贴**，或用 `;` / `&&` 手动连接

## 5.3 编译

```bash
cd Blink
ls                      # 必须看到 Makefile
make -j8
```

`make` 是一个"按需编译"的调度器，不是编译器本身。它做的事：

1. 读 Makefile
2. 对比每个 `.c` 和它生成的 `.o` 的修改时间
3. 只重编"`.c` 比 `.o` 新"的文件

所以第一次编十几秒，之后只改 `main.c` 再 make，一两秒出结果。

`-j8` = jobs 8，最多同时跑 8 个 gcc 进程。M1 MacBook Air 是 8 核，正好。不写就是 `-j1` 单线程。

- 想自动匹配核数：`make -j$(sysctl -n hw.ncpu)`
- **出错了先别用 -j8**：多线程下错误信息会交错打印，看不清是哪个文件报的错。先 `make clean && make` 单线程跑一遍

成功结尾：

```
arm-none-eabi-size build/Blink.elf
   text    data     bss     dec     hex filename
   3380      12    1572    4964    1364 build/Blink.elf
```

## 5.4 读懂 size 输出

| 项 | 值 | 放在哪 | 含义 |
|----|-----|--------|------|
| text | 3380 B | Flash | 代码指令 + 常量（含中断向量表、启动代码、HAL 库） |
| data | 12 B | Flash + RAM 各一份 | 有初值的全局变量（初值存 Flash，启动时拷到 RAM） |
| bss | 1572 B | RAM | 无初值/零初值的全局变量（HAL 内部状态、uwTick），不占 Flash |
| dec / hex | 4964 / 0x1364 | — | 前三项合计 |

**F103C8T6 资源账单**：

```
Flash 占用  3380 + 12 = 3392 B / 65536 B = 5.2%
RAM  占用  12 + 1572  = 1584 B / 20480 B = 7.7%
（再减去链接脚本默认预留的 Heap 512B + Stack 1KB）
可用 RAM 还剩约 17 KB
```

值得注意的对比：只点个灯，text 就占 3380 字节；纯寄存器操作只要 200 字节左右。那 3KB 的差距就是 HAL 库的代价——它用体积换你少查手册。

## 5.5 验证链接结果（可选，但很有教学价值）

```bash
arm-none-eabi-objdump -h build/Blink.elf | grep -E "\.text|\.data|\.bss"
head -2 build/Blink.hex
```

第一条应看到 `.text` 的 VMA 是 `0800xxxx`（Flash），`.data` / `.bss` 是 `2000xxxx`（RAM）。

第二条第一行应是 `:020000040800F2`，`0800` 就是 Flash 基地址。

**第二行更有意思**：

```
:10000000 00500020 4DC00088 ...
```

拆开看，这就是中断向量表的前两项：

| 字节 | 小端解析 | 是什么 |
|------|----------|--------|
| `00 50 00 20` | 0x20005000 | SRAM 顶部，MSP 初值（栈顶）。0x20000000 + 0x5000 = 20480，正好 20KB 末尾 |
| `4D C0 00 08` | 0x0800C04D | 略过末位 1 得 0x0800C04C，Reset_Handler 地址。最低位为 1 是 Thumb 标志 |

想继续追，可以跑：

```bash
arm-none-eabi-nm build/Blink.elf | grep -iE "_estack|Reset_Handler|main$"
```

应看到 `20005000 T _estack`、`0800c04c T Reset_Handler`，和上面的字节一一对应。

---

# 第 6 章 写第一行代码

## 6.1 USER CODE 区域规则

打开 `Core/Src/main.c`，拉到最底下：

```c
  /* USER CODE BEGIN WHILE */
  while (1)
  {
    /* USER CODE END WHILE */

    /* USER CODE BEGIN 3 */
  }
  /* USER CODE END 3 */
```

改成：

```c
  /* USER CODE BEGIN WHILE */
  while (1)
  {
    HAL_GPIO_TogglePin(LED_GPIO_Port, LED_Pin);
    HAL_Delay(500);

    /* USER CODE END WHILE */

    /* USER CODE BEGIN 3 */
  }
  /* USER CODE END 3 */
```

> **铁律**：CubeMX 重新生成代码时，只保留 `USER CODE BEGIN/END` 之间你写的东西，其余全部覆盖。代码必须写在标记里面，否则下次点 GENERATE 就全没了。

## 6.2 LED_Pin 到底是什么

CubeMX 根据你填的 User Label 自动生成：

```c
#define LED_Pin GPIO_PIN_13
```

鼠标悬停，VSCode 显示它最终展开成 `((uint16_t)0x2000)`。

0x2000 是第 13 位：

```
0x2000 = 0010 0000 0000 0000   （二进制，从右往左第 13 位是 1）
         第13位 = 2^13 = 8192 = 0x2000
```

正好对应 PC13：端口 C 的第 13 号引脚。

ST 这么写是把"引脚号"翻译成"寄存器里的位掩码"。HAL_GPIO_TogglePin 底层最终要操作 `GPIOC->ODR` 或 `GPIOC->BSRR`，那里每一位对应一个引脚。所以 `LED_Pin` 本质上就是一个数字 8192，不是变量，没有内存地址，编译时就被替换掉了。

对比 51：`sbit LED = P1^0;` 是位寻址；STM32 是 32 位端口加位掩码，所以得用 0x2000 这种方式指定第 13 位。

## 6.3 改完重新编译

```bash
make -j8
```

text 应该从 3380 涨一点点。如果还是 3380，说明 main.c 没被重编（可能没保存）。

---

# 第 7 章 VSCode 配置与工程管理

## 7.0 前置：先核对扩展

VSCode 本身只是编辑器，一个编译器都不带。所有"能写能被看懂"的能力都来自扩展。

```bash
code --list-extensions | grep -Ei "cpptools|cortex-debug|serial-monitor|makefile"
```

| 扩展 | 必需性 | 作用 | 缺了会怎样 |
|------|--------|------|------------|
| ms-vscode.cpptools | 必须 | 语法高亮、跳转、补全、查错 | .c 文件显示成纯文本 |
| marus25.cortex-debug | 必须 | F5 一键烧录 + 断点调试（后台调 OpenOCD） | 按 F5 没反应，只能手敲 openocd |
| marus25.cortex-debug-dp-stm32f1 | 强烈建议 | Cortex-Debug 的 STM32F1 器件支持包 | 外设寄存器面板空白，看不到 GPIOC->ODR |
| ms-vscode.vscode-serial-monitor | 建议 | VSCode 内看串口输出 | 要另开终端敲 picocom |
| ms-vscode.makefile-tools | 可选 | 解析 Makefile、编译错误定位到行 | 只能滚动终端找错误 |

装：

```bash
code --install-extension ms-vscode.cpptools
code --install-extension marus25.cortex-debug
code --install-extension marus25.cortex-debug-dp-stm32f1
code --install-extension ms-vscode.vscode-serial-monitor
```

装完 `Cmd+Shift+P` -> `Reload Window` 让扩展生效。

> 别装 PlatformIO：它是一整套独立工具链，会和你现在这套 gcc + make + OpenOCD 争抢同一批文件。也别装各种"语法高亮增强"，会和 cpptools 打架。

## 7.1 红色波浪线是假报错

改代码时会看到 `未定义标识符 "uint16_t"`，或者 `LED_Pin` 下面画红线。

**这是 VSCode 的 C/C++ 扩展（IntelliSense）没配好，不影响编译。**

| | 谁在管 | 报红线有影响吗 |
|---|---|---|
| 红线、跳转、补全 | VSCode C/C++ 扩展 | 不影响编译 |
| 真正编译 | make -> arm-none-eabi-gcc | 只看它 |

判断方法：跑 `make`。能过就说明代码没问题，只是编辑器没配对。

## 7.2 修复：c_cpp_properties.json

在工程根目录建 `.vscode/c_cpp_properties.json`：

```json
{
  "configurations": [
    {
      "name": "STM32F103",
      "includePath": [
        "${workspaceFolder}/Core/Inc",
        "${workspaceFolder}/Drivers/STM32F1xx_HAL_Driver/Inc",
        "${workspaceFolder}/Drivers/STM32F1xx_HAL_Driver/Inc/Legacy",
        "${workspaceFolder}/Drivers/CMSIS/Device/ST/STM32F1xx/Include",
        "${workspaceFolder}/Drivers/CMSIS/Include"
      ],
      "defines": ["USE_HAL_DRIVER", "STM32F103xB"],
      "compilerPath": "/usr/local/bin/arm-none-eabi-gcc",
      "cStandard": "c11",
      "cppStandard": "c++17",
      "intelliSenseMode": "gcc-arm"
    }
  ],
  "version": 4
}
```

两个要点：

- `includePath` 就是 make 输出里那一串 `-I` 参数，原样搬过来
- `compilerPath` 先跑 `which arm-none-eabi-gcc` 确认真实路径

不想手写也可以：`Cmd+Shift+P` 输入 `C/C++: Edit Configurations (UI)`，图形界面里填。

## 7.3 tasks.json：把 make 变成快捷键

建 `.vscode/tasks.json`：

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "build",
      "type": "shell",
      "command": "make",
      "args": ["-j8"],
      "options": { "cwd": "${workspaceFolder}/Blink" },
      "group": { "kind": "build", "isDefault": true },
      "problemMatcher": ["$gcc"]
    },
    {
      "label": "rebuild",
      "type": "shell",
      "command": "make clean && make -j8",
      "options": { "cwd": "${workspaceFolder}/Blink" },
      "group": "build",
      "problemMatcher": ["$gcc"]
    },
    {
      "label": "flash",
      "type": "shell",
      "command": "openocd",
      "args": ["-f", "interface/stlink.cfg", "-f", "target/stm32f1x.cfg",
               "-c", "program build/Blink.elf verify reset exit"],
      "options": { "cwd": "${workspaceFolder}/Blink" },
      "dependsOn": "build",
      "problemMatcher": []
    },
    {
      "label": "probe",
      "type": "shell",
      "command": "st-info",
      "args": ["--probe"],
      "problemMatcher": []
    }
  ]
}
```

关键字段：

| 字段 | 作用 |
|------|------|
| `options.cwd` | **命令在哪个目录执行**。打开父目录时必须写 `${workspaceFolder}/Blink` |
| `problemMatcher: ["$gcc"]` | 把 gcc 报错解析进「问题」面板，双击跳转到出错行 |
| `dependsOn: "build"` | flash 前自动先编译，保证烧的是最新代码 |
| `group.isDefault` | 让 `Cmd+Shift+B` 直接触发 build |

## 7.4 launch.json：F5 一键调试

建 `.vscode/launch.json`：

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug Blink (ST-Link)",
      "type": "cortex-debug",
      "request": "launch",
      "servertype": "openocd",
      "cwd": "${workspaceFolder}/Blink",
      "executable": "${workspaceFolder}/Blink/build/Blink.elf",
      "device": "STM32F103C8",
      "configFiles": ["interface/stlink.cfg", "target/stm32f1x.cfg"],
      "openOCDLaunchCommands": [
        "adapter speed 1000",
        "reset_config srst_only srst_nogate connect_assert_srst"
      ],
      "runToEntryPoint": "main",
      "preLaunchTask": "build",
      "svdFile": "${workspaceFolder}/.vscode/STM32F103.svd"
    }
  ]
}
```

按 F5 后自动完成：**编译 -> 烧录 -> 停在 main 第一行**。

| 字段 | 作用 |
|------|------|
| `executable` | 要调试的 .elf，路径写错会报 No such file |
| `preLaunchTask: "build"` | F5 前自动先跑 build 任务 |
| `runToEntryPoint: "main"` | 烧完直接停在 main，不往下跑 |
| `reset_config ... connect_assert_srst` | **避开 F103 最常见的 init mode failed**，用复位按住再连的方式 |
| `svdFile` | 外设寄存器面板的数据源，没这文件则面板空白，不影响其他 |

### svd 文件怎么来

`launch.json` 里的 `svdFile` 是让调试时能看到 `GPIOC->ODR` 第 13 位实时值的。找一下扩展自带没带：

```bash
find ~/.vscode/extensions -iname "*STM32F103*.svd" 2>/dev/null
```

- 找到 -> 把路径填进 `svdFile`
- 找不到 -> 把 `svdFile` 那一行删掉，编译、烧录、断点、看变量全部正常，只是外设面板空着

## 7.5 ${workspaceFolder} 到底指哪

这是配置里最容易错的地方。它指**你用 VSCode 打开的那个根目录**。

| 打开方式 | workspaceFolder | 配置该怎么写 |
|----------|-----------------|--------------|
| `code Blink`（打开工程本身） | `.../stm32-cs/Blink` | `"cwd": "${workspaceFolder}"`、`"executable": "${workspaceFolder}/build/Blink.elf"` |
| `code stm32-cs`（打开父目录） | `.../stm32-cs` | `"cwd": "${workspaceFolder}/Blink"`、`"executable": "${workspaceFolder}/Blink/build/Blink.elf"` |

打开父目录时还有一个连带陷阱：`${workspaceFolderBasename}` 会被解析成 `stm32-cs`，所以不能写 `build/${workspaceFolderBasename}.elf`（会找 `stm32-cs.elf`），必须写死 `Blink`。

### 两种打开方式的取舍

| 方式 | 好处 | 坏处 |
|------|------|------|
| 打开父目录 | 一个窗口管所有工程 | IntelliSense 只能指向一个工程；每个工程都要单独配一套 |
| 打开工程目录 | 配置最简单，不用写子目录名 | 一次只看得到一个工程 |

只做一个工程就 `code Blink`；已经有一堆实验工程、想在一个窗口横跳，就打开父目录。

## 7.6 .vscode 放错位置的坑

`.vscode` 必须**正好**在 workspace 根目录下，里面的 `tasks.json` / `launch.json` 必须是**直接子文件**。

正确：

```
stm32-cs/
  .vscode/
    tasks.json
    launch.json
    c_cpp_properties.json
```

错误（多套了一层，VSCode 读不到）：

```
stm32-cs/
  .vscode/
    .vscode/          <- 多出来的一层
      tasks.json
```

**为什么会这样**：zip 内部本身就带一层 `.vscode/` 目录。如果你把 zip 下载到 `.vscode` 里、又在 `.vscode` 里解压，就会变成 `.vscode/.vscode/tasks.json`。

**检查**：

```bash
ls -a .vscode
```

必须直接看到四个 json，不能有子文件夹。

**修复**（把文件平铺出来，忽略 zip 内的目录层级）：

```bash
cd ~/stm32-cs/.vscode
unzip -o -j 你的配置包.zip -d .
```

`-j` 的意思是 junk paths —— **丢掉 zip 里的所有目录层级，只把文件解出来**。这是解压配置包最省事的参数，以后再遇到"解压后多一层"的问题，加上它就不会错。

---

# 第 8 章 硬件接线与烧录

## 8.1 ST-Link 接线（四根）

| ST-Link | 开发板 |
|---------|--------|
| 3.3V | 3.3V |
| GND | GND |
| SWDIO | SWDIO（PA13） |
| SWCLK | SWCLK（PA14） |

- **不要接 5V**，可能烧板
- 板上 BOOT0 跳线帽保持在 `0`

## 8.2 烧录

```bash
# 1 确认识别
st-info --probe         # 期望：STM32F103C8, flash 64KB, sram 20KB

# 2 烧录（在 Blink 目录下）
openocd -f interface/stlink.cfg -f target/stm32f1x.cfg \
  -c "program build/Blink.elf verify reset exit"
```

`program ... verify reset exit` 是四个动作：烧录、校验、复位、退出。跑完 PC13 的灯应该 1Hz 闪。

## 8.3 CH340 的两个用途

| 硬件 | 协议 | 用途 | 能烧录吗 |
|------|------|------|----------|
| ST-Link V2 | SWD | 日常烧录 + 在线调试 | 是，主力 |
| CH340 | UART（PA9=TX / PA10=RX） | printf 调试输出 | 能，但只在救砖时用 |

**CH340 烧录的原理（救命通道）**：F103 内部有一块 ST 出厂写死的 System Memory，里面是 ISP bootloader，能通过串口接收固件。

用法：BOOT0 拨到 1 -> 复位 -> 用 STM32CubeProgrammer 选 UART 方式烧录 -> BOOT0 拨回 0。

**这是你唯一的救命通道**：万一 `SYS > Debug` 忘了选 Serial Wire，SWD 被复用成普通 GPIO，ST-Link 全废，但串口 ISP 还能救回来。

> 别指望板子上那个 micro-USB 口当串口用：那个口接的是 PA11/PA12 的 USB Device，不是 UART，插上电脑只有一个"无法识别的 USB 设备"。

## 8.4 假芯片问题

市面上便宜的"蓝板"常是 CKS32 / APM32 等国产替代，标着 STM32F103C8T6 但不是 ST 原厂。表现是 ST-Link 识别异常或烧录报错。

用 `st-info --probe` 读出的 flash 大小和芯片 ID 对一下。

---

# 第 9 章 常见问题速查

| 现象 | 原因 | 解法 |
|------|------|------|
| 点 Refresh 后进度条卡住不动 | 联网拉 ST 服务器索引，国内极慢 | 点 Cancel，改用离线包 From Local |
| Project location name can't be Empty | Project Location 栏空着或含非法字符 | 点 Browse 选文件夹，别手打，别用 ~ |
| cd: no such file or directory | 路径写错：/User 少 s、/Blink 多斜杠 | / 开头是绝对路径，不加是相对路径 |
| 两条命令只执行了第一条 | 多行粘贴被拼成一行 | 逐条粘贴，或用 ; 连接 |
| 未定义标识符 uint16_t（红线） | IntelliSense 没配 include 路径 | 配 c_cpp_properties.json，不影响 make |
| make 报 arm-none-eabi-gcc: command not found | 交叉编译器没装或环境变量未生效 | brew install --cask gcc-arm-embedded，然后新开终端窗口 |
| 链接报 region RAM overflowed | 全局数组超过 20KB | 减小数组，或用 malloc/外部 SRAM |
| 烧录后灯不亮 | while(1) 里还是空的 | 加 TogglePin 和 Delay，只写在 USER CODE 区 |
| 烧完代码全被覆盖了 | 代码写在 USER CODE 区外面 | 必须写在 BEGIN/END 之间 |
| ST-Link 突然连不上 | SYS Debug 忘了选 Serial Wire | 只能用串口 ISP 救砖 |
| 中文/空格路径编译报怪错 | Makefile 里空格是分隔符 | 工程放纯英文无空格路径 |
| 点 HCLK 输入 72 但它变红 | HSE 没选 Crystal | 回 Pinout 页 RCC 里改 |
| ADC 采样数据乱跳 | ADC 时钟超 14MHz | ADC Prescaler 改 /6 |
| 改了 CubeMX 配置，但代码没变化 | 只按了 Cmd+S，没点 GENERATE CODE | 保存只存 .ioc，代码要显式生成 |
| F5 报 No such file: stm32-cs.elf | 打开父目录，但配置用了 ${workspaceFolderBasename} | executable 写死成 `${workspaceFolder}/Blink/build/Blink.elf` |
| tasks.json 放进去了，但 Cmd+Shift+B 没反应 | .vscode 多套了一层，或没 Reload Window | `ls -a .vscode` 确认四个 json 是直接子文件 |
| 解压配置包后多出一层 .vscode | zip 内部自带 .vscode 目录 | 用 `unzip -o -j`，-j 丢弃目录层级 |
| make 在父目录跑，报 no rule to make target | cwd 指错了 | tasks.json 里 `options.cwd` 设为 `${workspaceFolder}/Blink` |
| F5 报 init mode failed | 复位方式不对，或 SWD 引脚被关 | 加 `connect_assert_srst`；若还不行只能串口 ISP 救砖 |
| 外设寄存器面板空白 | 缺 svd 文件 | 找到 STM32F103.svd 填进 svdFile，或删掉那一行 |

---

# 附录 A CubeMX 术语对照表

## 主界面四大标签页

| 英文 | 中文 | 干什么 |
|------|------|--------|
| Pinout & Configuration | 引脚与外设配置 | 点引脚、开外设 |
| Clock Configuration | 时钟树配置 | 配 PLL、系统主频 |
| Project Manager | 工程管理 | 芯片型号、工具链、生成代码 |
| Tools | 工具 | 功耗计算等 |

## Pinout 左侧分类

| 英文 | 中文 |
|------|------|
| System Core | 系统核心（GPIO/NVIC/RCC/SYS/DMA/看门狗） |
| Analog | 模拟（ADC/DAC/COMP/OPAMP） |
| Timers | 定时器（TIMx/RTC/IWDG） |
| Connectivity | 通信外设（USART/I2C/SPI/CAN/USB） |
| Middleware and Software Packs | 中间件（FreeRTOS/FATFS/LwIP） |

## GPIO 配置项

| 英文 | 中文 |
|------|------|
| GPIO output level | 输出初始电平（High/Low） |
| GPIO mode | Output Push Pull 推挽 / Output Open Drain 开漏 / Input 输入 |
| GPIO Pull-up/Pull-down | 上拉 / 下拉 / 无 |
| Maximum output speed | 最大输出速度（Low/Medium/High/Very High） |
| User Label | 用户标签，生成宏用，强烈建议填 |
| Alternate Function | 复用功能 |

## 时钟页与工程页

| 英文 | 中文 |
|------|------|
| Input frequency | 晶振输入频率 |
| PLL Source Mux | PLL 时钟源选择 |
| System Clock Mux | 系统时钟源选择 |
| AHB / APB1 / APB2 Prescaler | 分频系数 |
| HCLK / PCLK1 / PCLK2 | 各总线实际频率 |
| Toolchain / IDE | 工具链（MDK-ARM / STM32CubeIDE / Makefile） |
| Generate peripheral initialization as a pair of .c/.h files | 每外设单独生成一对源码 |
| Keep User Code when re-generating | 重新生成时保留用户代码 |
| Copy only necessary library files | 只复制用到的库文件 |

---

# 附录 B F103C8T6 资源速查

| 项目 | 参数 |
|------|------|
| 内核 | ARM Cortex-M3 |
| 主频 | 72 MHz |
| Flash | 64 KB（0x08000000 起） |
| SRAM | 20 KB（0x20000000 至 0x20005000） |
| 封装 | LQFP48 |
| 板载 LED | PC13，低电平点亮 |
| 晶振 | 8 MHz HSE（外部） |
| 串口 1 | PA9 = TX，PA10 = RX |
| SWD | PA13 = SWDIO，PA14 = SWCLK |

---

# 附录 C 命令速查

```bash
# 环境验收
arm-none-eabi-gcc --version
openocd --version
st-info --probe
which arm-none-eabi-gcc

# 工程操作
cd /Users/你的用户名/stm32-cs/Blink
code .
ls
make -j8
make clean && make

# 查看结果
arm-none-eabi-size build/Blink.elf
arm-none-eabi-objdump -h build/Blink.elf | grep -E "\.text|\.data|\.bss"
head -2 build/Blink.hex
arm-none-eabi-nm build/Blink.elf | grep -iE "_estack|Reset_Handler|main$"

# 烧录
openocd -f interface/stlink.cfg -f target/stm32f1x.cfg \
  -c "program build/Blink.elf verify reset exit"

# 排查
system_profiler SPUSBDataType | grep -A5 -i stlink
picocom -b 115200 /dev/tty.usbserial-xxxx
```

---

# 附录 D 环境自检清单

## D.1 软件（不需要板子，现在就能全部验证）

按顺序跑，每条都要有输出才算过：

| 序 | 命令 | 通过标准 |
|----|------|----------|
| 1 | `arm-none-eabi-gcc --version` | 显示 arm-none-eabi-gcc 13.x |
| 2 | `openocd --version` | 显示 Open On-Chip Debugger 0.12.x |
| 3 | `st-info --version` | 显示 stlink 版本 |
| 4 | `brew list --versions openocd stlink` | 两个都有版本号 |
| 5 | `code --list-extensions \| grep -Ei "cpptools\|cortex-debug"` | 至少 4 条 |
| 6 | `cd Blink && make -j8` | 出现 text/data/bss 三行 |
| 7 | `ls -a .vscode` | 四个 json 是直接子文件，没有子目录 |

## D.2 硬件（板子到手后）

| 序 | 命令 / 动作 | 通过标准 |
|----|-------------|----------|
| 1 | ST-Link 四线接好，插上转接头 | 板子电源灯亮 |
| 2 | `st-info --probe` | 打印 STM32F103C8，flash 64KB，sram 20KB |
| 3 | `openocd ... -c "program build/Blink.elf verify reset exit"` | 出现 Verified OK 和 Resetting |
| 4 | 观察 PC13 | 1Hz 闪烁 |

## D.3 五分钟最小验证流程

如果只想确认"这套环境真能干活"，按这个顺序走一遍：

```bash
# 1 编译
cd /Users/你的用户名/stm32-cs/Blink
make -j8

# 2 插上 ST-Link，确认芯片
st-info --probe

# 3 烧录
openocd -f interface/stlink.cfg -f target/stm32f1x.cfg \
  -c "program build/Blink.elf verify reset exit"

# 4 看灯
```

任何一步失败，用第 1.8 节的报错归位表判断是哪一层的问题。

## D.4 硬件清单

| 物品 | 用途 | 备注 |
|------|------|------|
| STM32F103C8T6 最小系统板 | 主角 | 俗称蓝板 / 蓝丁板 |
| ST-Link V2 | 烧录 + 调试 | 只接 3.3V / GND / SWDIO / SWCLK 四根 |
| USB-TTL（CH340） | 串口打印、救砖 | 接 PA9(TX) / PA10(RX) |
| Type-C 公转 USB-A 母转接头 | Mac 接 ST-Link | **必须支持数据传输**，充电专用的插上没反应 |
| 面包板 + 杜邦线 | 接线 | 公对母最常用 |

---

# 结语：这套流程的价值

走完一遍，你已经从"只会点 Keil 的按钮"到知道每一步在干什么：

- 知道 `arm-none-eabi` 里的 `none` 是什么意思
- 知道 `.text` 为什么在 0x0800 而 `.bss` 在 0x2000
- 知道 `.hex` 第二行的四个字节是栈顶和 Reset_Handler
- 知道 `USER CODE` 区域为什么不能乱写
- 知道 ST-Link 只是个硬件桥，真正干活的是 OpenOCD

这些知识在 Keil 里是看不见的——它们被藏起来了。**看懂之后，换任何芯片、任何工具链（Keil、IAR、CubeIDE、PlatformIO、CMake）你都只需要查"那个工具的按钮在哪"，底层逻辑完全一样。**

真正卡住新手的从来不是英文界面，而是"不知道自己在做什么"。现在你知道了。
