
# I2C 总线笔记
| 项 | 值 |
|---|---|
| 全称 | Inter-Integrated Circuit（集成电路间总线），Philips/NXP 提出 |
| 线数 | 2 根：SCL（时钟）+ SDA（数据）[1](@index-ref?id=1) |
| 通信方式 | 同步、串行、半双工 [1](@index-ref?id=2)[2](@index-ref?id=3) |
| 拓扑 | 多主多从，靠地址区分 [1](@index-ref?id=4) |
| 电气结构 | 开漏输出 + 外部上拉电阻 [3](@index-ref?id=5) |
| 空闲电平 | SCL = 1, SDA = 1 [4](@index-ref?id=6) |
| 速率 | 标准 100 kbps / 快速 400 kbps / 高速 3.4 Mbps [5](@index-ref?id=7) |
| 地址 | 7 位（可寻址 128 个）或 10 位 [5](@index-ref?id=8) |
| 上拉典型值 | 3.3V 系统 2.2~4.7 kΩ；5V 系统 4.7~10 kΩ [1](@index-ref?id=9) |
| 总线电容上限 | 400 pF [6](@index-ref?id=10)[7](@index-ref?id=11) |
| 通信距离 | 板级，通常 ≤ 1 m [3](@index-ref?id=12) |

---

## 1. 为什么用 I2C

- 引脚极简：2 根线挂几十个设备，从机靠唯一地址区分 [2](@index-ref?id=13)
- 同步通信：有 SCL 时钟线，从机跟着节拍走，不像串口依赖双方波特率精度 [2](@index-ref?id=14)
- 半双工：收发共用 SDA，同一时刻单向 [2](@index-ref?id=15)
- 适用场景：MCU 接低速外设——传感器、EEPROM、RTC、触摸 IC、PMIC [8](@index-ref?id=16)

**与串口的根本差异**：串口异步（各自数时间）、点对点；I2C 同步（主机给时钟）、总线型。

---

## 2. 物理层

### 2.1 两根线

| 线 | 方向 | 作用 |
|---|---|---|
| SCL (Serial Clock) | 主机驱动 | 同步节拍，所有设备跟随时钟 [1](@index-ref?id=17) |
| SDA (Serial Data) | 双向 | 传地址和数据 [3](@index-ref?id=18) |

### 2.2 开漏输出（Open-Drain）—— I2C 的硬件根基

所有设备的 SDA/SCL 引脚**必须是开漏（或开集）输出**[3](@index-ref?id=19)：

- **输出 0**：内部开关闭合，强行把线拉到 GND（主动动作）
- **输出 1**：开关断开（高阻态），放手，由外部上拉电阻把线拉高（被动状态）

> **关键理解：I2C 里发"1"就是"放手"。** [9](@index-ref?id=20)

**为什么不能用推挽（Push-Pull）**：推挽有上下两个管子，A 设备输出高（上管接 VDD）、B 设备输出低（下管接 GND）时，VDD 与 GND 被直接短路，电流上百 mA，会烧管。开漏杜绝了这种可能 [10](@index-ref?id=21)。

### 2.3 上拉电阻

因为设备只会拉低、不会拉高，**SDA 和 SCL 都必须各接一个上拉电阻到 VCC**，空闲时把线拉高 [3](@index-ref?id=22)[11](@index-ref?id=23)。

**取值受两个约束夹击**：

| 约束 | 阻值倾向 | 后果 |
|---|---|---|
| 上升沿不能太慢（RC 充电） | 越小越快 | 太大 → 上升沿变缓 → 高速下采样错 |
| 灌电流不能超标 | 越大越安全 | 太小 → 超过端口电流承受力 |

参考取值 [1](@index-ref?id=24)：

| 供电 | 典型阻值 |
|---|---|
| 3.3V 系统 | 2.2 kΩ ~ 4.7 kΩ |
| 5V 系统 | 4.7 kΩ ~ 10 kΩ |
| 工程常用默认 | 4.7 kΩ |

速率越高，上拉电阻应越小 [8](@index-ref?id=25)。

### 2.4 线与逻辑（Wired-AND）

多个开漏输出并联在同一根线：**任一个拉低 → 整线为低；全部放手 → 上线拉电阻拉高**[9](@index-ref?id=26)。

| 设备A | 设备B | 设备C | 总线 |
|---|---|---|---|
| 拉低 | 放手 | 放手 | **低** |
| 放手 | 放手 | 放手 | **高** |
| 拉低 | 拉低 | 拉低 | **低** |

即"所有输出相与"，故名"线与"[3](@index-ref?id=27)。

**线与带来的四个能力**：
1. 多设备共线不短路
2. 多主仲裁不损坏硬件
3. 从机时钟拉伸（流控）
4. ACK 靠"从机拉低 SDA"实现

### 2.5 电气限制

- 总线电容 ≤ 400 pF（限制挂载设备数量与线长）[6](@index-ref?id=28)[7](@index-ref?id=29)
- 标准模式线长 ≈ 1 m，快速模式 ≈ 0.3 m

---

## 3. 协议层时序

### 3.1 空闲状态

无通信时：**SCL = 1，SDA = 1**（弱上拉）[4](@index-ref?id=30)。所有器件输出级截止，处于释放总线状态 [12](@index-ref?id=31)。

### 3.2 三条时序铁律

1. **SCL 高电平期间，SDA 必须保持稳定**（接收方此时采样）[3](@index-ref?id=32)
2. **SDA 只允许在 SCL 低电平期间改变** [3](@index-ref?id=33)
3. **SCL 高电平期间 SDA 跳变 = 起始/停止信号**（这是规则 1 必须守的原因）[11](@index-ref?id=34)

记法：**SCL 高时"看数据"，SCL 低时"换数据"** [8](@index-ref?id=35)。

### 3.3 起始条件 START

- 条件：**SCL 为高时，SDA 由高 → 低** [3](@index-ref?id=36)[11](@index-ref?id=37)
- 只能由主机产生 [6](@index-ref?id=38)
- 步骤：先保持 SCL 高，把 SDA 拉低，再拉低 SCL 准备传输 [13](@index-ref?id=39)
- 含义：总线"开会"，所有设备开始监听地址 [9](@index-ref?id=40)

### 3.4 停止条件 STOP

- 条件：**SCL 为高时，SDA 由低 → 高** [3](@index-ref?id=41)[11](@index-ref?id=42)
- 含义：总线"散会"，回到空闲 [9](@index-ref?id=43)
- START/STOP 是帧的边界，无独立帧头帧尾编码 [2](@index-ref?id=44)

### 3.5 重复起始 Repeated START

不发 STOP，直接再产生一次 START。用于"写寄存器地址 → 连续读数据"场景，**不释放总线，避免被别的设备抢走**[13](@index-ref?id=45)。优于 STOP + START 组合 [7](@index-ref?id=46)。

### 3.6 位传输与字节格式

- 每位对应一个 SCL 脉冲，**高位先发（MSB First）** [3](@index-ref?id=47)[11](@index-ref?id=48)
- 传输单位：字节（8 位），**每字节后跟 1 位应答位，共 9 个 SCL 周期** [13](@index-ref?id=49)[6](@index-ref?id=50)
- 数据在 SCL 上升沿被采样 [9](@index-ref?id=51)
- 一次传输的字节个数不固定，但每字节都必须有应答位 [12](@index-ref?id=52)

### 3.7 ACK / NACK

- 主机发完 8 位后**释放 SDA**
- **ACK**：接收方在第 9 个时钟把 SDA 拉低 → "收到了" [3](@index-ref?id=53)[11](@index-ref?id=54)
- **NACK**：接收方不动，SDA 保持高 → 出错 / 地址找不到 / 结束 [11](@index-ref?id=55)
- **主机作接收方时**：中间字节发 ACK 让从机继续发，**最后一字节必须发 NACK** 告诉从机停止 [14](@index-ref?id=56)

> **漏发最后一个 NACK** → 多读一个字节、数据错位，是标准库代码最常见漏项。

---

## 4. 寻址

### 4.1 地址位宽

- **7 位地址**：可寻址 128 个设备（保留地址除外约 112 个）[8](@index-ref?id=57)[5](@index-ref?id=58)
- **10 位地址**：首字节前 5 位固定 `11110`，次字节为地址低位 [7](@index-ref?id=59)
- 实际单片机应用中常按 8 位处理，需做换算 [11](@index-ref?id=60)

### 4.2 寻址字节的构成（最关键的两个坑之一）

主机发 START 后的**第一个字节**是：
```

Bit7 Bit6 Bit5 Bit4 Bit3 Bit2 Bit1 | Bit0  
└──────── 7 位从机地址 ────────┘ └─ R/W：0=写, 1=读

```

**7 位地址在总线上要"左移一位"，最低位腾给读写位**：

$$地址字节 = (7位设备地址 \ll 1) \mid R/W$$

例：7 位地址 `0x50`

| 方向 | 计算 | 8 位地址字节 |
|---|---|---|
| 写 | `0x50 << 1 \| 0` | **0xA0** |
| 读 | `0x50 << 1 \| 1` | **0xA1** |

[15](@index-ref?id=61)[4](@index-ref?id=62)[16](@index-ref?id=63)

**坑**：库函数参数要的是 **7 位地址**（0x50），不是 0xA0。若把 0xA0 当 7 位地址传进去，库内部再左移 → 变成 0x40，从机不应答。

### 4.3 AT24C02 实例

7 位地址 = **高 4 位固定 `1010`** + **低 3 位由 A0/A1/A2 引脚电平决定** [17](@index-ref?id=64)[12](@index-ref?id=65)
```

1010 A2 A1 A0

```

- A2/A1/A0 全接地（模块默认）→ 7 位地址 = `1010000b` = **0x50** [18](@index-ref?id=66)
- 8 种组合 → **一条总线最多挂 8 片 AT24C02**（地址 0x50~0x57）[18](@index-ref?id=67)
- 写地址 **0xA0**，读地址 **0xA1** [19](@index-ref?id=68)
- **注意**：这是"器件地址"，与"内部存储地址（0x00~0xFF）"是两层概念 [20](@index-ref?id=69)

---

## 5. 典型通信流程

### 5.1 向从机写数据（写寄存器）
```

1. Master: START
2. Master: 设备地址 + R/W=0 → 等 ACK
3. Slave : ACK
4. Master: 寄存器/存储地址(8位) → 等 ACK
5. Slave : ACK
6. Master: 数据(8位) → 等 ACK
7. Slave : ACK  
    （6~7 可重复，连续写多个字节）
8. Master: STOP

```
[13](@index-ref?id=70)[11](@index-ref?id=71)

### 5.2 从从机读数据

读之前必须**先"伪写"一次**，把要读的地址告诉从机，再重复起始切到读：
```

1. Master: START
2. Master: 设备地址 + 0(写) → 等 ACK
3. Slave : ACK
4. Master: 要读的寄存器地址(8位) → 等 ACK
5. Slave : ACK
6. Master: START（重复起始，不发STOP）
7. Master: 设备地址 + 1(读) → 等 ACK
8. Slave : ACK
9. Slave : 数据(8位)  
    10.Master: ACK（继续读）/ NACK（最后一个字节）  
    11.Master: STOP

````
[11](@index-ref?id=72)[21](@index-ref?id=73)[16](@index-ref?id=74)

### 5.3 为什么必须"两次启动"

因为读写方向变了，必须重新发一次带"读"标志的地址。中间用**重复起始**而非 STOP，避免释放总线被别人抢占 [21](@index-ref?id=75)[13](@index-ref?id=76)。

---

## 6. 进阶机制

### 6.1 时钟拉伸（Clock Stretching）

从机处理不过来时，**主动拉低 SCL 延长低电平**，告诉主机"等一下"；主机检测到 SCL 没被拉高就等待 [5](@index-ref?id=77)[3](@index-ref?id=78)。

这是 I2C 天生的硬件流控，也是靠"线与"实现（从机也能拉低 SCL）[3](@index-ref?id=79)。

**坑**：STM32 硬件 I2C 主机模式对从机时钟拉伸的处理有限，某些从机可能导致超时；应放宽超时，按从机手册最坏情况留余量。

### 6.2 多主仲裁（Arbitration）

多个主机同时发送时，**逐位比较自己发出的电平与总线实际电平**：

- 自己发 0，总线 0 → 继续
- **自己发 1，总线却是 0** → 有别人在拉低，自己仲裁失败，退出转为从接收 [5](@index-ref?id=80)

**基于 SDA 的"线与"逻辑，逐位比较、无损、不烧硬件** [5](@index-ref?id=81)。

### 6.3 时钟同步

所有主机输出的时钟信号做"与"操作，形成同步时钟（由 SCL 的线与特性实现）[5](@index-ref?id=82)[6](@index-ref?id=83)。

---

## 7. 与其它总线对比

| 项 | 串口 USART | I2C |
|---|---|---|
| 线数 | TX/RX 2 根 | SCL/SDA 2 根 |
| 拓扑 | 点对点 | 总线型，多主多从 |
| 时钟 | 异步（双方约定波特率） | 同步（主机给 SCL） |
| 方向 | 全双工 | 半双工 |
| 选设备 | 靠物理接口（一个口一个设备） | 靠地址 |
| 速率 | 可达 Mbps | 100 k~3.4 M |
| 用途 | 模块间、调试 | 板内低速外设 [8](@index-ref?id=84) |

---

## 8. STM32 实现

### 8.1 路线 A：软件模拟 I2C（GPIO 位翻转）

**GPIO 必须配成开漏输出**：

```c
GPIO_InitStruct.GPIO_Mode = GPIO_Mode_Out_OD;   // 不能是 Out_PP
GPIO_InitStruct.GPIO_Pin  = GPIO_Pin_6;         // SCL
GPIO_Init(GPIOB, &GPIO_InitStruct);
````

**为什么必须开漏**：SDA 是双向的——主机既要写（拉低），又要读从机 ACK（需放手让从机拉低）。开漏才能"放手"，推挽做不到 。

**核心 6 个函数**：

|函数|作用|
|---|---|
|`I2C_Start()`|SCL 高时 SDA 拉低|
|`I2C_Stop()`|SCL 高时 SDA 放高|
|`I2C_SendByte(b)`|循环 8 次逐位发（MSB 先发），每位移完拉高 SCL 再拉低|
|`I2C_RecvByte()`|循环 8 次，SCL 高时读 SDA|
|`I2C_SendAck(bit)`|第 9 拍：拉低=ACK，放手=NACK|
|`I2C_CheckAck()`|第 9 拍读 SDA，判断是否应答|

**位发送的精髓**（三条铁律的代码化）：

```
void I2C_SendByte(uint8_t Byte)
{
    for (i = 0; i < 8; i++) {
        I2C_W_SDA(Byte & (0x80 >> i));  // SCL 低时改变数据
        I2C_W_SCL(1);                    // SCL 高期间数据稳定，从机采样
        I2C_W_SCL(0);                    // 拉低，允许下一位变化
    }
}
```

**注意**：GPIO 模拟时关键操作间要插延时，满足 tSU_STA 等建立时间要求 。

### 8.2 路线 B：硬件 I2C 外设

```
/* 时钟：I2C1 在 APB1！ */
RCC_APB1PeriphClockCmd(RCC_APB1Periph_I2C1, ENABLE);
/* GPIO 配成复用开漏：GPIO_Mode_AF_OD */

I2C_InitStruct.I2C_Mode = I2C_Mode_I2C;
I2C_InitStruct.I2C_ClockSpeed = 100000;
I2C_InitStruct.I2C_AcknowledgedAddress = I2C_AcknowledgedAddress_7bit;
I2C_Init(I2C1, &I2C_InitStruct);
I2C_Cmd(I2C1, ENABLE);
```

**标准库事件驱动流程**（查 EV 事件）：

|事件|含义|
|---|---|
|EV5|起始条件已发出|
|EV6|地址已发出、收到 ACK|
|EV8|一个数据字节正在发送|
|EV8_2 (BTF)|字节发送完成，可发 STOP|

```
I2C_GenerateSTART(I2C1, ENABLE);
while (!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_MODE_SELECT));   // EV5
I2C_Send7bitAddress(I2C1, 0x50, I2C_Direction_Transmitter);    // 传 7 位地址
while (!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_TRANSMITTER_MODE_SELECTED)); // EV6
I2C_SendData(I2C1, mem_addr);
while (!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_BYTE_TRANSMITTING));         // EV8
I2C_SendData(I2C1, data);
while (!I2C_CheckEvent(I2C1, I2C_EVENT_MASTER_BYTE_TRANSMITTED));          // EV8_2
I2C_GenerateSTOP(I2C1, ENABLE);
```

**注意**：`I2C_Send7bitAddress` 传的是 **7 位地址（0x50）**，库自动拼读写位——**不要传 0xA0**。

### 8.3 总线归属与时钟倍率

|外设|挂载总线|
|---|---|
|GPIO / USART1 / AFIO|**APB2**|
|**I2C1** / USART2 / 定时器|**APB1**|

用硬件 I2C 时，**APB1 时钟必须 ≥ I2C 速率的 4 倍（标准模式）或 6 倍（快速模式）** 。

---

## 9. AT24C02 专项

### 9.1 参数

|项|值|
|---|---|
|容量|2 Kbit = 256 字节，地址 0x00~0xFF|
|组织结构|256 × 8 bit|
|页大小|**8 字节**（页写缓冲器）|
|接口|I2C，最高 400 kHz（1.7V）/ 1 MHz（2.5~5V）|
|工作电压|1.7 ~ 5.5 V|
|写周期|最长 **5 ms**（典型 5~10 ms）|
|器件地址|0x50（A2/A1/A0 接地）|
|WP 引脚|高=写保护（只读），低=允许读写|

### 9.2 页写陷阱（数据损坏头号原因）

- **一次页写最多 8 字节**，且**不能跨页**
- **跨页会回卷到页首，覆盖本页开头数据**
- 安全做法：按页边界切片，遇页首重新发 START + 地址分段写

```
/* 分页写：每 8 字节一页，不跨页 */
while (len > 0) {
    chunk = 8 - (startAddr % 8);            // 到本页末尾还剩几字节
    if (chunk > len) chunk = len;
    Mem_Write(0xA0, startAddr, data, chunk);
    HAL_Delay(5);                            // 必须等写周期
    startAddr += chunk; data += chunk; len -= chunk;
}
```

### 9.3 写周期等待（必须轮询，不能死等）

收到 STOP 后 EEPROM 进入内部写周期（5~10 ms），**期间不响应任何寻址** 。此时立刻读一定失败。

**正确做法：轮询 ACK**——反复发 START + 0xA0，直到从机应答；**必须加超时计数**，防止从机挂死时死等：

```
void EE_WaitReady(void)
{
    uint16_t retry = 0;
    while (retry++ < 200) {           // 超时保护
        I2C_GenerateSTART(I2C1, ENABLE);
        if (地址应答) break;
    }
}
```

> 轮询 ACK 比"固定延时 5 ms"更可靠——它直接反映器件是否真的写完。

### 9.4 存储复位（上电/异常后）

协议中发生中断、掉电或系统复位后，可用以下步骤复位总线 ：

1. 产生 **9 个时钟周期**
2. 当 SCL 为高时保证 SDA 也为高
3. 产生一个起始条件

---

## 10. 故障排查

### 10.1 排查顺序（照此走，别乱猜）

|顺序|查什么|对应症状|
|---|---|---|
|1|**上拉电阻有没有焊、阻值对不对**（3.3V 用 4.7 kΩ）|完全无响应 / 间歇失败|
|2|**7 位地址算错没**（0x50 vs 0xA0）|收不到 ACK|
|3|**逻辑分析仪抓波形**：有 START？地址字节对？有 ACK？|——|
|4|**从机忙吗**（EEPROM 写周期内不应答，要轮询）|写完后立刻读失败|
|5|**线太长 / 器件太多 → 电容超标 >400 pF**|高速率出错，降速就正常|
|6|**总线死锁**（SDA/SCL 被拉低不释放）|线一直为低|

**上电自检**：用万用表量 SCL/SDA 空闲电平，应稳定在 3.3V 左右；量到 0V 说明上拉没接好或外设未正确初始化 。

### 10.2 总线死锁与"9 个时钟脉冲"恢复

**现象**：SDA 被从机一直拉低，主机发什么都没用，整条总线瘫痪。

**原因**：多为通信中途主机复位/中断——从机正等着第 9 个时钟，主机不再发时钟，SDA 被钉在低电平。

**恢复方法**：把 SCL 配成 GPIO 输出，**手动发 9 个时钟脉冲**，让从机把卡住的字节吐完释放 SDA，再补一个 STOP

```
void I2C_BusRecovery(void)
{
    SDA_H();                                  // 释放 SDA
    for (clk = 0; clk < 9; clk++) {
        SCL_H(); delay_us(5);
        SCL_L(); delay_us(5);
    }
    I2C_Start();                              // 产生起始条件测试
}
```

**为什么是 9 个**：一个字节 8 位 + 1 个 ACK = 9 个时钟。

⚠️ 必须先切成普通 GPIO 模式，硬件 I2C 外设挂死状态下发不出脉冲。

### 10.3 地址扫描（定位硬件问题的第一道防线）

遍历 0~127 的 7 位地址，逐个试探应答 ：

```
for (addr = 0; addr < 128; addr++) {
    if (HAL_I2C_IsDeviceReady(&hi2c1, addr << 1, 1, 10) == HAL_OK)
        printf("Found device at 0x%02X\n", addr);
}
```

扫不到任何设备 → 基本是硬件问题（上拉、供电、接线）；扫到多个 → 多为电平异常残留。

---

## 11. 易错点清单

|#|易错点|后果|
|---|---|---|
|1|GPIO 配成推挽（`Out_PP`）而非开漏|违反开漏结构，多设备可能短路/通信失败|
|2|库函数传 8 位地址（0xA0）当 7 位地址|再左移 → 0x40，收不到 ACK|
|3|读最后一个字节忘记发 NACK|多读一字节、数据错位|
|4|用 STOP + START，而非 Repeated START|释放总线后被别人抢占|
|5|页写跨页|数据回卷覆盖，写坏|
|6|写后不等写周期就立刻读|NACK / 数据错乱|
|7|上拉电阻过大（如 10 kΩ）跑 400 kΩ 以上速率|上升沿变缓，采样错|
|8|总线挂死不恢复，直接重发|一直失败；应 9 脉冲 + 重新初始化|
|9|I2C1 的时钟错开成 APB2|外设不工作（I2C1 在 **APB1**）|
|10|忘记配 SDA 方向切换（软件模拟时）|读不到 ACK|

---
## 12. 一句话总结

> **I2C 用两根线，靠"开漏 + 上拉"实现"线与"；主机用地址点名，从机用"拉低 SDA"应答；SCL 高时看数据，SCL 低时换数据。**
