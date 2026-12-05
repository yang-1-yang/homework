# STM32 学习笔记（F103）

> 整理自课堂笔记、例程实践和两个小车项目。前半部分按标准外设库（StdPeriph）的路子写，定时器、输入捕获、HAL 库那几章按 CubeMX + HAL 写，遇到会标出来。
>
> 覆盖：GPIO、定时器、PWM、ADC、串口、I2C、SPI、DMA、编码器、MPU6050、VL53L0X、PID、中断、FLASH、RTC、低功耗、看门狗，最后是循迹小车的项目复盘。
>
> 图片放在 `assets/` 目录，按章编号（`ch04-03.png` 是第 4 章第 3 张）。
>
> 本文件由各分章笔记合并而成，内容与分章一致。日常翻阅建议看分章文件；需要整体检索或导出时用这一份。

## 目录

- [[#第 1 章 GPIO 与时钟系统]]
- [[#第 2 章 定时器基础]]
- [[#第 3 章 PWM 与输出比较]]
- [[#第 4 章 ADC 模数转换]]
- [[#第 5 章 USART 串口通信]]
- [[#第 6 章 I2C 通信]]
- [[#第 7 章 SPI 通信]]
- [[#第 8 章 DMA 直接存储器访问]]
- [[#第 9 章 正交编码器与测频测周]]
- [[#第 10 章 MPU6050 六轴传感器]]
- [[#第 11 章 VL53L0X 激光测距]]
- [[#第 12 章 PID 闭环控制]]
- [[#第 13 章 中断与 NVIC]]
- [[#第 14 章 FLASH 与 volatile]]
- [[#第 15 章 RTC 与 Unix 时间戳]]
- [[#第 16 章 PWR 电源控制]]
- [[#第 17 章 看门狗]]
- [[#第 18 章 项目实战：循迹小车]]

---

## 第 1 章 GPIO 与时钟系统

GPIO 是入门第一个外设，也是最容易被低估的一个。点灯、按键、驱动蜂鸣器看起来简单，但「为什么我的代码写了没反应」这个问题，十有八九出在两件事上：**时钟没开**，或者**模式配错**。

### 1.1 门控时钟：不开时钟，配置全是白写

STM32 用的是**门控时钟**机制。芯片上电复位以后，几乎所有外设的时钟都是关着的，此时外设的寄存器你写进去也没有用——不是写不进去，是外设的电路压根没在工作，配置自然不会生效。

所以我们配置任何外设，第一步永远是开时钟：

```c
RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOB, ENABLE);  // 打开 GPIOB 的时钟
```

这个设计的好处是省电。一颗芯片上几十个外设，实际用到的往往不到十个，其余的都关着，功耗就下来了。代价是每用一个外设就多一行开时钟的代码，忘了就调试半天。

那么问题来了：某个外设挂在哪条总线上？F103 的总线结构大致是这样：

![F103 时钟树与总线结构](assets/ch01-04.png)

记住几条就够用了：

| 总线 | 常见外设 |
| --- | --- |
| AHB | 内核、DMA、SRAM、FLASH 接口 |
| APB2（72 MHz） | GPIOA~E、AFIO、USART1、SPI1、ADC1/2、TIM1、TIM8 |
| APB1（36 MHz） | USART2/3、I2C1/2、SPI2、TIM2~TIM7、PWR、BKP、看门狗 |

> 坑：GPIO 和 AFIO 都在 APB2，但很多人写 `RCC_APB1PeriphClockCmd` 去开 GPIO，编译不报错，灯就是不亮。开时钟的函数名里那个 APB1/APB2 是要自己对上的。

APB1 上的定时器还有个细节：因为 APB1 是 36 MHz，而定时器需要 72 MHz，所以定时器的时钟会被硬件自动乘以 2。算定时时间的时候别按 36 MHz 算，否则周期差一倍。

### 1.2 GPIO 的八种模式

每个引脚可以配成 8 种模式，分成输入、输出两大类。这八种模式的名字最好背下来，因为配引脚时就是在里面挑一个。

**输入类（4 种）**

| 模式 | 特点 | 典型用途 |
| --- | --- | --- |
| 浮空输入 `GPIO_Mode_IN_FLOATING` | 引脚电平完全由外部决定 | 串口 RX、外部已有上下拉的信号 |
| 上拉输入 `GPIO_Mode_IPU` | 内部接上拉电阻，默认读到高电平 | 按键接法为「按下接地」 |
| 下拉输入 `GPIO_Mode_IPD` | 内部接下拉电阻，默认读到低电平 | 按键接法为「按下接高」 |
| 模拟输入 `GPIO_Mode_AIN` | 断开数字电路，直接送 ADC | ADC 采样的引脚 |

上拉、下拉、浮空的区别，本质就是引脚悬空时默认是什么电平：

![上拉、下拉与浮空输入](assets/ch01-02.png)

![上拉电阻在引脚悬空时提供默认高电平](assets/ch01-03.png)

一句话：**上拉电阻把悬空的引脚拉到高电平，下拉电阻把它拉到低电平，两个都不开就是浮空**——浮空时电平不确定，读出来是随机的，所以按键、开关这类输入一般不用浮空。

**输出类（4 种）**

| 模式 | 特点 | 典型用途 |
| --- | --- | --- |
| 推挽输出 `GPIO_Mode_Out_PP` | 能主动输出高、也能主动输出低 | 点灯、蜂鸣器、普通数字输出 |
| 开漏输出 `GPIO_Mode_Out_OD` | 只能主动拉低，高电平靠外部上拉 | I2C 的 SCL/SDA |
| 复用推挽 `GPIO_Mode_AF_PP` | 引脚交给片上外设控制 | 串口 TX、SPI 的 SCK/MOSI、PWM 输出 |
| 复用开漏 `GPIO_Mode_AF_OD` | 同上，但输出级是开漏 | 硬件 I2C 的引脚 |

推挽和开漏的区别，看电路最直接：

![推挽接法与开漏接法](assets/ch01-01.png)

- **推挽**：上面一个 P-MOS、下面一个 N-MOS，像两只手推拉。输出高时上管导通、引脚接到 VDD；输出低时下管导通、引脚接到 GND。高低电平都有驱动力。
- **开漏**：只有下管。输出低时引脚接地；输出高时下管断开，引脚**悬空**，只能靠外面的上拉电阻拉高。所以开漏输出「1」其实是「松手」，不是「推上去」。

开漏的这个特性正是 I2C 能挂在一条总线上的原因：谁都只能把线拉低，不会出现一个器件输出高、另一个输出低而短路的情况。第 6 章会详细讲。

还有一点容易混：**复用（AF）模式意味着引脚的控制权交给了外设**。配成 `AF_PP` 之后，你再用 `GPIO_SetBits` 去写这个引脚是没用的，波形由定时器、串口这些外设自己产生。

### 1.3 配置引脚

标准库的方式是填一个结构体，然后交给 `GPIO_Init()`。要同时配置多个引脚时，用**按位或 `|`** 把它们组合起来（有 1 则为 1）：

```c
GPIO_InitTypeDef GPIO_InitStructure;

GPIO_InitStructure.GPIO_Pin   = GPIO_Pin_1 | GPIO_Pin_11;  // 一次配 PB1 和 PB11
GPIO_InitStructure.GPIO_Mode  = GPIO_Mode_IPU;             // 上拉输入
GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;          // 输出速度，输入模式可不管
GPIO_Init(GPIOB, &GPIO_InitStructure);
```

`GPIO_Speed` 只对输出模式有意义，指的是引脚翻转的驱动速度。速度越高，边沿越陡，同时电磁干扰也越大。点灯、按键这类慢速信号给 2 MHz 就够，SPI、PWM 这类才需要 50 MHz。

### 1.4 读电平与写电平

输入和输出的函数是分开的，别混用。

| 函数 | 作用 | 返回 |
| --- | --- | --- |
| `GPIO_ReadInputData(GPIOx)` | 读整个端口 16 个引脚 | `uint16_t`，每一位对应一个引脚 |
| `GPIO_ReadInputDataBit(GPIOx, pin)` | 读单个引脚 | 1 或 0 |
| `GPIO_ReadOutputDataBit(GPIOx, pin)` | 读输出寄存器里锁存的值 | 1 或 0 |
| `GPIO_SetBits(GPIOx, pin)` | 置高电平 | — |
| `GPIO_ResetBits(GPIOx, pin)` | 置低电平 | — |
| `GPIO_WriteBit(GPIOx, pin, bit)` | 直接写指定电平 | — |

用哪个很清楚：**接单个引脚的传感器、按键，一律用 `GPIO_ReadInputDataBit()`**，返回 1（高）或 0（低），代码最直白。要一次读一组并行数据（比如并口屏幕、拨码开关组）才用 `GPIO_ReadInputData()`。

`GPIO_ReadOutputDataBit()` 读的不是引脚上的真实电压，而是输出数据寄存器（ODR）里锁存的值。引脚被外部拉低、或者配成了复用模式，这个函数读到的仍然是「你上次写的那个值」，所以它常用来做翻转判断。

### 1.5 按键扫描：消抖和松手触发

机械按键有个物理问题：按下和松开的瞬间，金属触点会弹跳几次，电平在 0 和 1 之间抖一下才稳定。这个抖动持续时间通常在 5~20 ms，人感觉不到，但单片机跑得快，一次按下可能被读成好几次。

所以按键必须**消抖**：检测到电平变化后等 20 ms，再确认一次。

下面的写法是基于「按下为低电平」的硬件（上拉输入，按键另一端接地）：

```c
uint8_t Key_GetNum(void)
{
    uint8_t KeyNum = 0;

    if (GPIO_ReadInputDataBit(GPIOB, GPIO_Pin_1) == 0)   // PB1 读到低，可能按下了
    {
        Delay_ms(20);                                    // 等抖动过去
        while (GPIO_ReadInputDataBit(GPIOB, GPIO_Pin_1) == 0);  // 死等松手
        Delay_ms(20);                                    // 松手也会抖，再等一下
        KeyNum = 1;
    }

    if (GPIO_ReadInputDataBit(GPIOB, GPIO_Pin_11) == 0)
    {
        Delay_ms(20);
        while (GPIO_ReadInputDataBit(GPIOB, GPIO_Pin_11) == 0);
        Delay_ms(20);
        KeyNum = 2;
    }

    return KeyNum;   // 0 无按键；1 = PB1；2 = PB11
}
```

这段代码有两个特点，值得说清楚：

1. **它是「松手触发」**。`while(... == 0);` 会卡在原地等你松手，松手之后才返回键值。好处是按一次只响应一次；坏处是按住不放时整个程序停在这里。
2. **按键电平的前提是硬件**。这里写「等于 0 表示按下」，前提是按键接成上拉输入。如果电路是按下接高电平，判断条件要改成 `== 1`，这一点换板子时必须核对原理图。

> 坑：`while` 死等松手在按键上没问题，但同样的写法用在传感器、串口上就会卡死程序。第 6 章 I2C 那段就用「超时退出」代替了死等，思路是一样的——不确定对方什么时候响应，就一定要设个上限。

### 1.6 LED 翻转（Toggle）

翻转就是每次调用把电平取反。假设 LED 接成「PA1 输出 0 点亮、输出 1 熄灭」：

```c
void LED1_Turn(void)
{
    if (GPIO_ReadOutputDataBit(GPIOA, GPIO_Pin_1) == 0)
    {
        GPIO_SetBits(GPIOA, GPIO_Pin_1);    // 当前是亮的，改成灭
    }
    else
    {
        GPIO_ResetBits(GPIOA, GPIO_Pin_1);  // 当前是灭的，改成亮
    }
}
```

读输出寄存器而不是读输入，是因为这里关心的是「我上次让它输出什么」，而不是引脚实际电平。

一个常用场景：主循环里 `Delay_ms(500); LED1_Turn();`，就是 1 Hz 的闪烁，用来确认程序还活着——比串口打印更省事。

### 1.7 模块化封装

外设多了以后，把所有代码堆在 `main.c` 里会很难受。常规做法是一个硬件一个 `.c/.h` 文件：

```
Project/
├── Hardware/
│   ├── LED.c / LED.h
│   ├── Key.c / Key.h
│   └── OLED.c / OLED.h
└── User/
    └── main.c
```

`.h` 文件开头一定要加**头文件保护**，防止被多个文件重复包含导致重复定义：

```c
#ifndef __BUZZER_H
#define __BUZZER_H

void Buzzer_Init(void);
void Buzzer_ON(void);
void Buzzer_OFF(void);

#endif
```

原理很简单：第一次包含时 `__BUZZER_H` 没定义，于是定义它、把内容包含进来；第二次再包含时它已经有定义了，整段被跳过。

### 1.8 HAL 里的对应写法

后面几章会用到 CubeMX + HAL，这里先把 GPIO 部分对上，省得来回翻。

```c
HAL_GPIO_WritePin(GPIOA, GPIO_PIN_0, GPIO_PIN_SET);    // 置高
HAL_GPIO_WritePin(GPIOA, GPIO_PIN_0, GPIO_PIN_RESET);  // 置低
HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_0);                 // 翻转
GPIO_PinState s = HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_0);  // 读，返回 GPIO_PIN_SET / RESET
```

模式名换成 `GPIO_MODE_OUTPUT_PP`、`GPIO_MODE_AF_PP`、`GPIO_MODE_INPUT` + `GPIO_PULLUP` 这种组合，意思和标准库一样：`OUTPUT_PP` 是普通推挽，`AF_PP` 是复用推挽。配成 `AF_PP` 之后 `HAL_GPIO_WritePin()` 对这个引脚失效，信号归外设管。

### 1.9 这一章容易错的地方

1. **忘开时钟**，尤其把 APB1/APB2 写反。配置不生效，先查这一行。
2. **按键判断电平写反**。代码里「0 表示按下」只对特定电路成立。
3. **输入引脚忘配模式**，默认是浮空输入，读出来是随机值。
4. **复用引脚还在手动写电平**。配了 AF 模式，就该由外设输出。
5. **`GPIO_Speed` 一律给 50 MHz**。低速信号没必要，边沿太陡反而增加干扰。
6. **开漏输出忘了加上拉电阻**，输出「1」时引脚是悬空的，读回来永远是 0。

---

## 第 2 章 定时器基础

定时器是 STM32 里最值钱的外设。PWM、输入捕获、编码器接口、定时中断，全都是同一个东西的不同用法——底子都是那个「数到多少就归零」的计数器。

把这一章的时基单元弄明白，后面几章就只是往外接东西。

### 2.1 时基单元：四件套

![定时器时基单元](assets/ch02-01.png)

一个定时器的核心就四个寄存器：

| 寄存器 | 全称 | 作用 | 白话 |
| --- | --- | --- | --- |
| `PSC` | 预分频器 | 把输入时钟除以 `PSC+1` | 决定「每秒数几下」 |
| `CNT` | 计数器 | 每个时钟加 1（或减 1） | 数到几了 |
| `ARR` | 自动重装寄存器 | CNT 数到 ARR 就归零重来 | 一圈数多少下 |
| `RCR` | 重复计数器 | 溢出几次才真正产生更新事件 | 高级定时器才有，数几圈算一圈 |

时钟进来先过 PSC 分频，变成计数脉冲，推动 CNT 往上加；CNT 加到 ARR，产生一次**更新事件（update）**，CNT 归零重来。

所以定时周期是：

```
T = (PSC + 1) × (ARR + 1) / f_clk
```

三个量随便调两个，第三个就定了。想让周期准，最好让 PSC 小、ARR 大——分频系数小，每步的粒度细，四舍五入的误差就小。

举个具体例子：时钟 72 MHz，要 10 ms 的定时中断。

```
72000000 × 0.01 = 720000        // 一个周期要数 72 万下
取 PSC = 71  →  计数时钟 = 72MHz / 72 = 1 MHz  →  每 1 μs 数一下
则 ARR = 720000 / 1 = 720000 - 1 = 7199
```

`PSC = 71`、`ARR = 7199`，就是 10 ms。注意这两个值都要减 1，因为硬件是「加 1 后比较」，写 0 表示不分频。

> 坑：`PSC` 和 `ARR` 都从 0 开始算。写 `PSC = 72` 得到的是 73 分频，周期就偏了 1.4%，短时间看不出来，做秒表就会慢慢跑偏。

### 2.2 计数模式

CNT 不一定只往上数，可以配成三种模式：

- **向上计数**：0 → ARR，溢出归零。最常用。
- **向下计数**：ARR → 0，下溢重装。
- **中央对齐（上下计数）**：0 → ARR → 0，一个周期里溢出两次。电机控制里常用，因为生成的 PWM 波形对称，谐波小。

PWM 那章讲的「PWM 模式 1 / 模式 2」，在不同计数模式下波形会反一下。初学一律用向上计数，别给自己找麻烦。

### 2.3 影子寄存器：为什么改了 ARR 定时器不跑飞

这是定时器设计里很妙的一处。

假设 CNT 正数到 5000，你突然把 ARR 从 9999 改成 100，如果硬件立刻生效，CNT 早就超过 100 了，它会一直数到 65535 溢出才回头——周期直接乱掉。

STM32 的做法是给 ARR 配一个**影子寄存器**：你写进去的值先存在预装载寄存器里，等这一轮数完、产生更新事件的那一刻，才整体搬到真正干活的寄存器（活动寄存器）。

![ARR 预装载与影子寄存器](assets/ch02-02.png)

图里红线是活动寄存器的值，黑线是影子寄存器的值。改了 ARR 之后，波形要等到下一个 update 事件才换成新周期，中间不会出现半个周期。

这个特性叫 **ARR 预装载（ARPE）**，标准库里对应 `TIM_ARRPreloadConfig(TIMx, ENABLE)`，一般默认开着。CCR 也有同样的机制，PWM 改占空比时不会出现毛刺，原因就在这。

### 2.4 定时中断怎么写

**标准库**：

```c
TIM_TimeBaseInitTypeDef TIM_TimeBaseStructure;

RCC_APB1PeriphClockCmd(RCC_APB1Periph_TIM2, ENABLE);

TIM_TimeBaseStructure.TIM_Prescaler     = 71;      // 72MHz / 72 = 1MHz
TIM_TimeBaseStructure.TIM_Period        = 7199;    // 1MHz 数 7200 下 = 10ms
TIM_TimeBaseStructure.TIM_CounterMode   = TIM_CounterMode_Up;
TIM_TimeBaseStructure.TIM_ClockDivision = TIM_CKD_DIV1;
TIM_TimeBaseStructure.TIM_RepetitionCounter = 0;
TIM_TimeBaseInit(TIM2, &TIM_TimeBaseStructure);

TIM_ITConfig(TIM2, TIM_IT_Update, ENABLE);   // 开更新中断
TIM_Cmd(TIM2, ENABLE);                       // 启动定时器

NVIC_EnableIRQ(TIM2_IRQn);                   // 别忘了开 NVIC

void TIM2_IRQHandler(void)
{
    if (TIM_GetITStatus(TIM2, TIM_IT_Update) == SET)
    {
        TIM_ClearITPendingBit(TIM2, TIM_IT_Update);   // 必须清标志
        // 这里写要周期执行的事
    }
}
```

**HAL**（CubeMX 配好时基之后）：

```c
HAL_TIM_Base_Start_IT(&htim1);   // 开启定时器 + 更新中断

// main.c 里重写这个回调，不用自己写中断函数
void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim)
{
    if (htim == &htim1)
    {
        HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_0);
    }
}
```

HAL 把「进中断 → 判断是哪个定时器 → 清标志」这一套包好了，你只管在回调里写业务。多个定时器共用一个回调时，用 `if (htim == &htimX)` 区分。

> 坑：`TIM_ITConfig` 开了中断但忘了 `NVIC_EnableIRQ`，程序永远不进中断函数，而且不报错。反过来，NVIC 开了但中断函数里忘了清标志，程序会卡在中断里反复进出，主循环看着像死机。

### 2.5 定时器怎么分工

F103 的定时器不是都一样的：

| 类型 | 定时器 | 能干什么 |
| --- | --- | --- |
| 高级定时器 | TIM1、TIM8 | 基础功能 + 互补输出 + 死区 + 刹车，专门驱动电机 |
| 通用定时器 | TIM2~TIM5 | 定时、PWM、输入捕获、编码器接口 |
| 基本定时器 | TIM6、TIM7 | 只能定时，给 DAC 或 ADC 当触发源 |

要注意的是：**只有带「通道」的定时器才能输出 PWM 或做输入捕获**。TIM6/TIM7 没有通道，只能当时基用。

还有一条实用的经验：**PWM 用通用定时器，定时中断用基本定时器**。这样两件事互不干扰，调 PWM 频率的时候不会影响你的系统节拍。TIM1 留给电机，是因为它有互补输出和死区，H 桥驱动缺了这两个会直通烧管。

### 2.6 这一章容易错的地方

1. **PSC/ARR 忘记减 1**，周期偏大一点点，长时间累积误差明显。
2. **中断里不清标志位**，程序卡死在中断。
3. **开了定时器中断忘了开 NVIC**，现象是「定时器好像没跑」。
4. **在中断里做耗时操作**（延时、刷屏、串口打印长字符串），主循环被拖慢。
5. **APB1 上的定时器按 36 MHz 算时钟**，实际是 72 MHz，算出来的周期差一倍。

---

## 第 3 章 PWM 与输出比较

PWM 是「数字引脚模拟出中间量」的经典手段。电机调速、LED 调光、舵机转角、加热功率，用的都是它。

### 3.1 输出比较（OC）是什么

定时器里有两个一直在较劲的寄存器：**CNT** 和 **CCR**。

- CNT 从 0 开始往上数，数到 ARR 归零；
- CCR 是你自己填的一个阈值。

**输出比较**就是硬件不停地把这两个值比一下，根据结果决定引脚输出高还是低。这个过程不需要 CPU 参与，配好之后引脚上自动就是方波。

![输出比较通道结构](assets/ch03-04.png)

一路通道里，CNT 和 CCRx 比较的结果会经过「模式选择」「极性选择」「输出使能」几道关卡，最后送到 OCx（正常输出）和 OCxN（互补输出）。所以同一个比较结果，能通过模式配成不同波形。

八种输出比较模式长这样：

![输出比较的八种模式](assets/ch03-03.png)

初学只需要记住两个：

- **PWM 模式 1**：CNT < CCR 时输出有效电平，CNT ≥ CCR 时输出无效电平。
- **PWM 模式 2**：和模式 1 完全反过来。

「有效电平」是高还是低，由**极性（Polarity）**决定。极性 High 就是有效=高电平，极性 Low 就是有效=低电平。

### 3.2 PWM 到底是什么

**PWM（Pulse Width Modulation，脉冲宽度调制）**：把一串固定频率的方波，通过改变高电平占的比例，等效出一个「中间值」。

前提是被控对象有**惯性**——电机有转动惯量，LED 有余辉，加热丝有热惯性。它们感受不到每一次开关，只感受到平均效果。所以 50% 占空比的方波加在电机上，效果就接近加一半电压。

![PWM 波形参数](assets/ch03-01.png)

三个参数：

- **周期 Ts** = TON + TOFF，对应频率 f = 1/Ts；
- **占空比 Duty** = TON / Ts，高电平占整个周期的比例；
- **分辨率** = 占空比能调的最小步长。

占空比越大，电机平均转速越高、LED 越亮。就这一句。

### 3.3 CNT 和 CCR 怎么配合出波形

设 ARR = 99，CCR = 30：

![CNT 与 CCR 比较产生 PWM](assets/ch03-02.png)

CNT 从 0 数到 99，每数一次都比较一下：

- CNT 从 0 数到 29 时，CNT < CCR，输出高电平；
- CNT 从 30 数到 99 时，CNT ≥ CCR，输出低电平；
- 数到 99 归零，重来一遍。

所以高电平占 30 个计数、低电平占 70 个计数，占空比 30%。

把 CCR 改成 60，高电平就变成 60%，波形不变、比例变了。**调占空比本质上就是改 CCR**。

### 3.4 三个公式

| 参数 | 公式 | 说明 |
| --- | --- | --- |
| 频率 | `f = f_clk / (PSC+1) / (ARR+1)` | 决定方波多快 |
| 占空比 | `Duty = CCR / (ARR+1)` | 高电平占比 |
| 分辨率 | `1 / (ARR+1)` | 占空比能调的步长 |

![ARR 决定周期，CCR 决定高电平时间](assets/ch03-05.png)

举例：72 MHz 时钟，要 1 kHz 的 PWM，分辨率 1%。

```
ARR + 1 = 100        →  ARR = 99，分辨率 1/100 = 1%
(PSC+1) = 72M / (1k × 100) = 720   →  PSC = 719
CCR = 30 时，占空比 = 30/100 = 30%
```

想提高分辨率就加大 ARR，但频率会跟着降——这是绕不开的取舍。电机调速用 1%~1% 的分辨率够了；如果做 LED 呼吸灯，觉得 100 级台阶太粗，可以把 ARR 加到 1000，频率降到 100 Hz 也不影响。

> 坑：ARR 一般取 `100 - 1`、`1000 - 1` 这种好算的值，但 `CCR` 千万别写成 `ARR`——`CCR = ARR` 时占空比是 100%，看着是好的，实际上 CNT 永远小于等于 CCR，波形再也不会翻转，某些模式下会输出恒定电平。

### 3.5 引脚重映射（AFIO）

一颗芯片的引脚是有限的。定时器、串口这些外设在设计时都给了**多套可选引脚**：一套默认位置，外加一到两套重映射位置。当默认引脚被别的功能占了，就可以把外设的信号「搬」到备用引脚上。

管理这套搬家的外设叫 **AFIO**（复用功能 I/O）。

```c
RCC_APB2PeriphClockCmd(RCC_APB2Periph_AFIO, ENABLE);      // 先开 AFIO 时钟
GPIO_PinRemapConfig(GPIO_PartialRemap_TIM2,  ENABLE);     // TIM2 部分重映射
GPIO_PinRemapConfig(GPIO_FullRemap_TIM2,     ENABLE);     // TIM2 完全重映射
GPIO_PinRemapConfig(GPIO_Remap_SWJ_JTAGDisable, ENABLE);  // 关掉 JTAG，释放引脚
```

最后一行值得单独说。STM32 复位后默认打开 JTAG/SWD 调试接口，占着 PA13、PA14、PA15、PB3、PB4 五个引脚。这几个引脚如果正好是你的 PWM 或按键要用的，就必须把 JTAG 关掉，只留 SWD 下载：

- `GPIO_Remap_SWJ_JTAGDisable`：关 JTAG，保留 SWD（推荐，还能下载和调试）；
- `GPIO_Remap_SWJ_Disable`：全关，连 SWD 也没了，下次下载得按住复位键，慎用。

> 坑：重映射改的是「信号从哪个引脚出去」，引脚本身的模式还得单独配成复用推挽。只改重映射不配 GPIO，波形出不来。

### 3.6 标准库配置流程

以 TIM2 通道 1（PA0）输出 1 kHz、50% 为例：

```c
void PWM_Init(void)
{
    GPIO_InitTypeDef GPIO_InitStructure;
    TIM_TimeBaseInitTypeDef TIM_TimeBaseStructure;
    TIM_OCInitTypeDef TIM_OCInitStructure;

    RCC_APB1PeriphClockCmd(RCC_APB1Periph_TIM2, ENABLE);
    RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA, ENABLE);

    // 1. 引脚配成复用推挽
    GPIO_InitStructure.GPIO_Pin   = GPIO_Pin_0;
    GPIO_InitStructure.GPIO_Mode  = GPIO_Mode_AF_PP;
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
    GPIO_Init(GPIOA, &GPIO_InitStructure);

    // 2. 时基：1kHz、分辨率 1%
    TIM_TimeBaseStructure.TIM_Prescaler     = 719;
    TIM_TimeBaseStructure.TIM_Period        = 99;
    TIM_TimeBaseStructure.TIM_CounterMode   = TIM_CounterMode_Up;
    TIM_TimeBaseStructure.TIM_ClockDivision = TIM_CKD_DIV1;
    TIM_TimeBaseStructure.TIM_RepetitionCounter = 0;
    TIM_TimeBaseInit(TIM2, &TIM_TimeBaseStructure);

    // 3. 输出比较通道
    TIM_OCInitStructure.TIM_OCMode      = TIM_OCMode_PWM1;    // PWM 模式 1
    TIM_OCInitStructure.TIM_OutputState = TIM_OutputState_Enable;
    TIM_OCInitStructure.TIM_OCPolarity  = TIM_OCPolarity_High; // 有效=高电平
    TIM_OCInitStructure.TIM_Pulse       = 50;                  // CCR = 50 → 50%
    TIM_OC1Init(TIM2, &TIM_OCInitStructure);

    TIM_OC1PreloadConfig(TIM2, TIM_OCPreload_Enable);  // CCR 预装载，改占空比不抖
    TIM_Cmd(TIM2, ENABLE);
}

// 运行中改占空比
void PWM_SetCompare(uint16_t ccr)
{
    TIM_SetCompare1(TIM2, ccr);   // 0~100
}
```

**HAL 版本**（CubeMX 里选 PWM Generation CH1，PSC=719、ARR=99）：

```c
HAL_TIM_PWM_Start(&htim2, TIM_CHANNEL_1);
__HAL_TIM_SET_COMPARE(&htim2, TIM_CHANNEL_1, 50);   // 改 CCR
```

CubeMX 里的对应配置项：

![CubeMX 的 PWM 通道配置](assets/ch03-06.png)

`Pulse` 就是 CCR 初值，`CH Polarity` 是极性，`Mode` 选 PWM mode 1。`Output compare preload` 要 Enable，不然改占空比的瞬间可能出现一个畸形周期。

### 3.7 电机和舵机两种用法

同样是 PWM，两种负载的脾气完全不同。

**直流电机（调速度）**

电机对频率不敏感，但要避开人耳能听到的范围，否则电机会「吱吱」响。常用 10~20 kHz。占空比直接对应平均电压：

```
占空比 0%   → 停
占空比 50%  → 半速左右（不是严格一半，因为负载和反电动势）
占空比 100% → 全速
```

注意电机不能直接接 IO，要经过驱动芯片（L298N、TB6612、DRV8871 之类）。IO 只能出 3.3 V、十几毫安，电机启动瞬间要几百毫安。

**舵机（调角度）**

舵机不认占空比，认**高电平时间**。标准舵机要求 50 Hz（周期 20 ms），高电平宽度：

| 高电平宽度 | 角度 |
| --- | --- |
| 0.5 ms | 0°（一端极限） |
| 1.5 ms | 90°（中位） |
| 2.5 ms | 180°（另一端极限） |

所以舵机的 PWM 频率必须固定在 50 Hz，ARR 固定，只改 CCR：

```
50 Hz、ARR = 19999（计数时钟 1 MHz，20 ms 周期）
CCR = 500   → 0.5 ms → 0°
CCR = 1500  → 1.5 ms → 90°
CCR = 2500  → 2.5 ms → 180°
```

> 坑：舵机给错频率会抖、会发热，甚至烧掉齿轮。给 1 kHz 的 PWM 过去，它会把每个周期都当成一个指令，行为完全不可预测。

### 3.8 这一章容易错的地方

1. **忘了配 GPIO 为复用推挽**，波形不出来。
2. **`TIM_SetCompare` 传的值超过 ARR**，占空比被钳在 100%。
3. **舵机用错频率**，必须 50 Hz。
4. **重映射后引脚模式和 AFIO 时钟没配**。
5. **改占空比时波形抖动**——把 CCR 预装载打开就好了。
6. **PWM 频率选在人耳范围（1~5 kHz）驱动电机**，会有明显啸叫。

---

## 第 4 章 ADC 模数转换

单片机只认识 0 和 1，读不懂电压。可现实里的量——电位器的位置、热敏电阻的温度、光敏电阻的亮度、电池的电量——全是连续变化的电压。要把它们送进单片机，中间必须有个翻译，这个翻译就是 ADC。

```
物理量 → 传感器变成电压 → ADC 采样 → 数字值 → 单片机计算判断
```

### 4.1 ADC 基本结构

![ADC 基本结构](assets/ch04-01.png)

左边是输入：16 个 GPIO 通道，加上内部的温度传感器和 VREFINT（内部参考电压）。

中间是**多路开关**，它负责把某一时刻选中的那一路接到 AD 转换器上——因为只有一个转换器，16 路要轮流用。

右边分了两组：

- **规则组（Regular）**：日常用的转换序列，最多 16 个通道，结果全部放进**同一个**数据寄存器。多通道时要注意覆盖问题。
- **注入组（Injected）**：高优先级，最多 4 个通道，可以打断正在进行的规则组转换。名字叫「注入」，就是插队的意思。它有自己的 4 个结果寄存器，不会和规则组抢。

对绝大多数应用来说，规则组够用了。注入组一般用在「电机过流保护」这种必须立刻采一次的场景。

![规则序列与注入序列](assets/ch04-07.png)

F103 的 ADC 是 **12 位**，所以转换结果是 0~4095。0 V 对应 0，3.3 V 对应 4095，中间线性对应：

```
电压 = 数字值 × 3.3 / 4095
```

`4095` 不是 `4096`，因为 12 位能表示的最大值是 2¹²-1。这个细节在要求精度的时候要算对。

### 4.2 采样深度是什么意思

「采样深度 12 位」的意思是：用 12 个二进制位来表示一个采样点。

![4 位与 8 位 ADC 的量化对比](assets/ch04-06.png)

拿 8 位举例：把 0~3.3 V 切成 2⁸ = 256 份，每份约 13 mV。输入 1.5 V，ADC 只能告诉你「落在第 115 份附近」。切得越细，能分辨的电压差越小。

12 位就是切成 4096 份，每份约 0.8 mV。这就是为什么 12 位比 8 位「准」——不是更正确，是分辨得更细。

### 4.3 逐次逼近：ADC 内部在干什么

F103 用的是 **SAR（Successive Approximation Register，逐次逼近型）** ADC。原理很像用天平称重量：先放最重的砝码，重了就拿下，轻了就留着，再从大到小一个个试。

![SAR ADC 原理](assets/ch04-02.png)

流程是这样：

1. 采样开关闭合，外部电压给内部采样电容充电，电容上的电压等于输入电压；
2. 开关断开，电容保住这个电压（**采样保持**）；
3. 内部 DAC 从最高位开始，一位一位地试：先假设是 1000 0000 0000，用 DAC 产生对应电压，和电容上的电压比；大了就把这一位清 0，小了就保留；
4. 12 位都比完，结果就是转换值。

图里那排从大到小的砝码，就是这个意思：

![12 次比较，每次一个时钟](assets/ch04-03.png)

12 位要试 12 次，每次消耗一个 ADCCLK 周期；再加上采样保持那 0.5 个周期的额外开销，所以**转换时间固定是 12.5 个 ADCCLK**。这个数字改不了，是硬件决定的。

### 4.4 采样时间：为什么需要「等一等」

采样阶段不是瞬间完成的。外部信号要通过采样开关的导通电阻、走线的电阻，给采样电容充电。电容充到和输入电压一样，才算采到真实的电压。

![采样电容的充电过程](assets/ch04-04.png)

图里能看得很清楚：开关闭合后，电容电压是一条上升曲线，越接近目标值上升越慢。如果采样时间太短，电容还没充满就断开开关，采到的电压偏低——**采样时间不够，读数就偏小，而且输入阻抗越大偏得越多**。

所以采样时间要按信号源的内阻来选。理论上最优采样时间有个公式：

![最优采样时间公式](assets/ch04-05.png)

```
Ts = (R_AIN + R_ADC) × C_ADC × ln(2^(N+2))
```

`R_AIN` 是信号源内阻，`R_ADC` 约 1 kΩ，`C_ADC` 约 8 pF，N 是采样深度（12）。实际工程里没人真的去算这个，而是按经验选：

| 信号源内阻 | 建议采样时间 |
| --- | --- |
| 运放输出、低阻分压（< 10 kΩ） | 7.5 或 13.5 周期 |
| 电位器、热敏电阻（10~100 kΩ） | 55.5 周期 |
| 高阻信号（> 100 kΩ） | 239.5 周期，或者加一级运放跟随 |

标准库的 `ADC_SampleTime_55Cycles5` 就是 55.5 个周期。初学者一路用它最保险，代价只是慢一点。

### 4.5 ADCCLK 与转换速度

ADC 的时钟 ADCCLK 不是直接给 72 MHz，而是由 PCLK2 分频得到：

```c
RCC_ADCCLKConfig(RCC_PCLK2_Div6);   // 72MHz / 6 = 12MHz
```

F103 的 ADC 手册规定 ADCCLK 最高 14 MHz，超了精度会下降甚至转换出错。常用的分频是 6（12 MHz）或 8（9 MHz）。

算一下 12 MHz、55.5 周期采样时的转换时间：

```
总时间 = (55.5 + 12.5) / 12MHz = 5.67 μs
采样率 ≈ 176 k 次/秒
```

换成 7.5 周期采样：

```
总时间 = (7.5 + 12.5) / 12MHz = 1.67 μs
采样率 ≈ 600 k 次/秒
```

所以「快」和「准」是矛盾的：采样时间短，速度快但精度差；采样时间长，准但慢。要按需要选。

### 4.6 配置与读数

```c
// 1. 时钟：ADCCLK = 72MHz / 6 = 12MHz
RCC_ADCCLKConfig(RCC_PCLK2_Div6);
RCC_APB2PeriphClockCmd(RCC_APB2Periph_ADC1, ENABLE);

// 2. 引脚配成模拟输入（关键，配错会读到怪值）
GPIO_InitStructure.GPIO_Pin  = GPIO_Pin_0;
GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AIN;
GPIO_Init(GPIOA, &GPIO_InitStructure);

// 3. 规则组通道：ADC1 的通道 0（PA0），排第 1 个，采样 55.5 周期
ADC_RegularChannelConfig(ADC1, ADC_Channel_0, 1, ADC_SampleTime_55Cycles5);

// 4. ADC 主体
ADC_InitTypeDef ADC_InitStructure;
ADC_InitStructure.ADC_Mode                = ADC_Mode_Independent;      // 独立模式
ADC_InitStructure.ADC_ScanConvMode        = DISABLE;                  // 不扫描
ADC_InitStructure.ADC_ContinuousConvMode  = DISABLE;                  // 单次转换
ADC_InitStructure.ADC_ExternalTrigConv    = ADC_ExternalTrigConv_None; // 软件触发
ADC_InitStructure.ADC_DataAlign           = ADC_DataAlign_Right;      // 右对齐
ADC_InitStructure.ADC_NbrOfChannel        = 1;
ADC_Init(ADC1, &ADC_InitStructure);

ADC_Cmd(ADC1, ENABLE);

// 5. 校准（每次上电做一次，省了会有固定偏差）
ADC_ResetCalibration(ADC1);
while (ADC_GetResetCalibrationStatus(ADC1));
ADC_StartCalibration(ADC1);
while (ADC_GetCalibrationStatus(ADC1));

// 6. 读一次
uint16_t ADC_GetValue(void)
{
    ADC_SoftwareStartConvCmd(ADC1, ENABLE);          // 启动转换
    while (!ADC_GetFlagStatus(ADC1, ADC_FLAG_EOC));  // 等转换结束
    return ADC_GetConversionValue(ADC1);             // 读结果（自动清 EOC）
}
```

几点值得说明：

- **`ADC_DataAlign_Right`**：12 位结果放在 16 位寄存器的低 12 位。左对齐是把结果顶到高位，方便直接当 16 位用，但读数要右移 4 位，容易搞错。用右对齐。
- **校准**是必须的，不校准的话读数会有几十个 LSB 的固定偏移。上电做一次就够。
- 单次转换模式下，每读一次都要重新 `SoftwareStartConvCmd`。

### 4.7 四种工作模式怎么选

| 模式 | ScanConvMode | ContinuousConvMode | NbrOfChannel | 场景 |
| --- | --- | --- | --- | --- |
| 单通道单次 | DISABLE | DISABLE | 1 | 需要时才读一次，例程最常见 |
| 单通道连续 | DISABLE | ENABLE | 1 | 一直盯着某一路电压 |
| 多通道扫描单次 | ENABLE | DISABLE | ≥2 | 触发一次，把几路全采完 |
| 多通道扫描连续 | ENABLE | ENABLE | ≥2 | 循环采多路，通常配 DMA |

多通道有个陷阱：**扫描模式下所有通道的结果都往同一个数据寄存器里塞**。比如配了通道 0、1、2 三个，转完一轮后寄存器里只剩通道 2 的值，前两个被覆盖了。

所以多通道必须配 **DMA**，让每个通道转换完立刻把结果搬到数组里：

```c
// 多通道 + DMA 的核心配置
ADC_InitStructure.ADC_ScanConvMode       = ENABLE;
ADC_InitStructure.ADC_ContinuousConvMode = ENABLE;
ADC_InitStructure.ADC_NbrOfChannel       = 3;

ADC_RegularChannelConfig(ADC1, ADC_Channel_0, 1, ADC_SampleTime_55Cycles5);
ADC_RegularChannelConfig(ADC1, ADC_Channel_1, 2, ADC_SampleTime_55Cycles5);
ADC_RegularChannelConfig(ADC1, ADC_Channel_2, 3, ADC_SampleTime_55Cycles5);

ADC_DMACmd(ADC1, ENABLE);

// DMA：外设地址不变（DR），内存地址递增，16 位，3 个
DMA_InitStructure.DMA_PeripheralBaseAddr = (uint32_t)&ADC1->DR;
DMA_InitStructure.DMA_MemoryBaseAddr     = (uint32_t)adc_buffer;
DMA_InitStructure.DMA_DIR                = DMA_DIR_PeripheralSRC;
DMA_InitStructure.DMA_BufferSize         = 3;
DMA_InitStructure.DMA_PeripheralInc      = DMA_PeripheralInc_Disable;
DMA_InitStructure.DMA_MemoryInc          = DMA_MemoryInc_Enable;
DMA_InitStructure.DMA_PeripheralDataSize = DMA_PeripheralDataSize_HalfWord;
DMA_InitStructure.DMA_MemoryDataSize     = DMA_MemoryDataSize_HalfWord;
DMA_InitStructure.DMA_Mode               = DMA_Mode_Circular;
```

配好之后 `adc_buffer[0..2]` 里就是三路的最新值，CPU 一行都不用管。这是 ADC 最好用的一种写法，第 8 章会专门讲 DMA。

### 4.8 换算与滤波

读回来的 0~4095 要变成人能看懂的量：

```c
// 变成电压（mV）
uint16_t mv = value * 3300 / 4095;

// 电池电压（前面有 1:2 分压电阻的话要乘回去）
uint16_t battery_mv = mv * 2;
```

ADC 读数天生会跳，最后一位上下浮动十几个数字很正常。常用的处理：

- **多次平均**：连采 8 次求和再除以 8，简单有效；
- **中值滤波**：连采 5 次，排序取中间那个，能干掉偶发的尖峰干扰；
- **一阶低通**：`filtered = filtered * 0.9 + new * 0.1`，反应慢但曲线平滑。

要判断「有没有超阈值」，别用单个采样值去比，容易误触发。用平均值，或者加一点回差。

> 坑：`GPIO_Mode_AIN` 一定要配。有人用 `GPIO_Mode_IPU` 去接 ADC 引脚，上拉电阻会把电压拉偏，读出来的值虽然「有变化」，但完全不准。

### 4.9 这一章容易错的地方

1. **ADCCLK 超过 14 MHz**，读数飘、精度掉。
2. **引脚没配成模拟输入**。
3. **忘了校准**，有固定偏差。
4. **多通道没配 DMA**，只能拿到最后一个通道的值。
5. **采样时间选太短**配高阻信号源，读数整体偏小。
6. **`4095` 写成 `4096`**，满量程换算差一点点。
7. **VREF 不是 3.3 V**。如果板子用 3.0 V 供电，换算系数要跟着改，不然所有电压都偏。

---

## 第 5 章 USART 串口通信

串口是调试的第一件武器。程序跑没跑、变量对不对、传感器有没有数据，靠串口打印比靠猜快一百倍。

学串口的时候建议一开始就把打印功能搭好，后面所有外设的调试都会轻松很多。

### 5.1 USART 的内部结构

**USART（Universal Synchronous/Asynchronous Receiver/Transmitter）**，通用同步/异步收发器。我们平时说的「串口」一般指它的**异步**模式，不需要额外的时钟线，靠双方约定好的波特率同步。

![USART 基本结构](assets/ch05-01.png)

结构分三块看：

**① 时钟部分**

`PCLK1/PCLK2` 进到**波特率发生器**，分频出双方共用的波特率时钟。USART1 挂 APB2（72 MHz），USART2/3 挂 APB1（36 MHz），所以同样的波特率，两个串口的 BRR 值不一样。

**② 发送通路（CPU → 外部）**

1. CPU 把数据写进**发送数据寄存器 TDR**；
2. 硬件自动把 TDR 的内容转到**发送移位寄存器**；
3. 在波特率时钟驱动下，移位寄存器把并行数据一位一位地推到 TX 引脚上，前面加起始位、后面加停止位。

TDR 和移位寄存器构成**两级缓冲**。移位寄存器正在往外发的时候，CPU 已经可以往 TDR 写下一个字节了——这就是连续发送不卡顿的原因。

**③ 接收通路（外部 → CPU）**

1. 数据从 RX 引脚进来，逐位移入**接收移位寄存器**；
2. 收满一帧（起始位 + 8 位数据 + 停止位），硬件把它整体转成并行，存进**接收数据寄存器 RDR**；
3. CPU 读 RDR 拿到数据。

接收侧也是两级缓冲：移位寄存器在收下一帧时，RDR 里可以存着上一帧。

引脚配置有讲究：

| 引脚 | 方向 | GPIO 模式 |
| --- | --- | --- |
| TX | MCU 输出 | **复用推挽**（AF_PP） |
| RX | MCU 输入 | 浮空输入或上拉输入 |

> 坑：USART 外设本身不能对外输出电平，必须经 GPIO 引脚引出。所以 TX 一定要配成复用推挽，如果配成普通推挽，引脚输出的是寄存器里那个值，不是串口波形，接到串口助手上一片乱码。

### 5.2 串口传的是字节，不是字符

串口线上跑的永远是 0 和 1 组成的字节。所谓「发送一个字符 A」，实际过程是：

![字符的编码与解码](assets/ch05-02.png)

```
发送方 'A' → 查 ASCII 表得到 0x41 → 逐位发到线上 → 接收方收到 0x41 → 查表还原成 'A'
```

这一步「查表」叫编码和解码。上位机串口助手在「文本模式」下帮你做了这层转换，你打「A」，它发 0x41；切到「HEX 模式」，你打「A」，它发的就是字符 `A` 本身的两个字节 `0x41 0x0A`（十六进制的字面写法）。

这也解释了为什么串口助手切错了模式会看到一堆乱码：它把字节按错误的规则解释成字符了。

### 5.3 为什么换行必须用 `\r\n`

这个问题初学必踩。

- **`\r`（Carriage Return，回车）**：光标回到本行最左边，不换行。
- **`\n`（Line Feed，换行）**：光标往下走一行，但**左右位置不变**。

名字来自老式打字机：回车是把打字头推回行首，换行是滚筒转一格。

如果只发 `\n`，Windows 的串口助手收到后只执行「下移一行」，光标还停在上次结束的位置，于是打印出来是阶梯状的：

```
HelloWorld
          NextLine
                    AnotherLine
```

所以单片机串口打印，换行一律写 `"\r\n"`：

```c
printf("Count = %d\r\n", count);
```

Linux 下 `\n` 就够（终端默认会自己做回车），但单片机代码往往两边都要看，统一用 `\r\n` 最省事。

### 5.4 波特率怎么算

异步串口没有时钟线，靠双方约好同一个波特率。常用的：9600、115200。波特率不一致，收到的就是乱码——这是串口通信第一号故障原因。

标准库直接给你算：

```c
USART_InitStructure.USART_BaudRate = 115200;
```

库函数内部按 `PCLK / (16 × 波特率)` 算 BRR 的值。手工算是：

```
USARTDIV = f_PCLK / (16 × Baud)
BRR = 整数部分 << 4 | 小数部分 × 16
```

72 MHz、115200 时 `USARTDIV ≈ 39.0625`，所以 BRR = 0x271。库帮你做了，知道原理就行。

### 5.5 初始化与收发

```c
void Serial_Init(void)
{
    GPIO_InitTypeDef GPIO_InitStructure;
    USART_InitTypeDef USART_InitStructure;

    RCC_APB2PeriphClockCmd(RCC_APB2Periph_USART1, ENABLE);
    RCC_APB2PeriphClockCmd(RCC_APB2Periph_GPIOA, ENABLE);

    // PA9 = TX，复用推挽
    GPIO_InitStructure.GPIO_Pin   = GPIO_Pin_9;
    GPIO_InitStructure.GPIO_Mode  = GPIO_Mode_AF_PP;
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
    GPIO_Init(GPIOA, &GPIO_InitStructure);

    // PA10 = RX，上拉输入
    GPIO_InitStructure.GPIO_Pin  = GPIO_Pin_10;
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_IPU;
    GPIO_Init(GPIOA, &GPIO_InitStructure);

    USART_InitStructure.USART_BaudRate            = 115200;
    USART_InitStructure.USART_WordLength          = USART_WordLength_8b;
    USART_InitStructure.USART_StopBits            = USART_StopBits_1;
    USART_InitStructure.USART_Parity              = USART_Parity_No;
    USART_InitStructure.USART_HardwareFlowControl = USART_HardwareFlowControl_None;
    USART_InitStructure.USART_Mode                = USART_Mode_Tx | USART_Mode_Rx;
    USART_Init(USART1, &USART_InitStructure);

    USART_Cmd(USART1, ENABLE);
}

// 发一个字节
void Serial_SendByte(uint8_t Byte)
{
    USART_SendData(USART1, Byte);
    while (USART_GetFlagStatus(USART1, USART_FLAG_TXE) == RESET);  // 等发完
}

// 发字符串
void Serial_SendString(char *String)
{
    while (*String)
    {
        Serial_SendByte(*String++);
    }
}
```

`USART_FLAG_TXE` 是「发送寄存器空」，表示 TDR 空了，可以写下一个字节。还有个 `USART_FLAG_TC` 是「发送完成」，表示移位寄存器也发完了——如果紧接着要切 RS485 的方向或者进低功耗，得等 TC，不然最后一个字节会被截断。

### 5.6 printf 重定向

有了 printf，打印变量就一行的事。做法是重写 `fputc`，让 printf 的每个字符都走串口：

```c
#include <stdio.h>

int fputc(int ch, FILE *f)
{
    Serial_SendByte(ch);
    return ch;
}
```

Keil 里还要在魔术棒 → Target 里勾上 **Use MicroLIB**，否则 printf 会卡在 semihosting 上不动。

> 坑：没勾 MicroLIB 时程序一调用 printf 就停在 `BKPT` 指令上，看起来像「卡死在第一个 printf」。这是新手最常见的「程序不跑」原因之一。

HAL 工程里没有 `fputc` 这套，一般自己写一个变参函数：

![用 va_list 实现自己的 printf](assets/ch05-03.png)

```c
void UART_Printf(const char *format, ...)
{
    char tmp[128];
    va_list argptr;
    va_start(argptr, format);
    vsnprintf(tmp, sizeof(tmp), format, argptr);
    va_end(argptr);
    HAL_UART_Transmit(&huart1, (uint8_t *)tmp, strlen(tmp), HAL_MAX_DELAY);
}
```

四步：`va_start` 拿到可变参数 → `vsnprintf` 按格式拼成字符串 → `va_end` 收尾 → 串口发出去。

`vsnprintf` 比 `sprintf` 安全，因为它限制长度，不会因为格式化出来的字符串太长而把栈冲掉。缓冲区 128 字节够用了，但打印长数组时要注意截断。

格式化的常见写法：

![printf 的格式化符号](assets/ch05-04.png)

```c
UART_Printf("脉宽 = %.1fus, 周期 = %.1fus, 占空比 = %.1f%%\r\n",
            pulseWidth, period, duty * 100);
```

`%.1f` 保留一位小数，`%%` 才是真正的百分号。

### 5.7 收数据：中断 + 状态机

轮询方式（`while (!USART_GetFlagStatus(USART1, USART_FLAG_RXNE));`）在数据来得慢的时候能用，但会一直占着 CPU。实际项目都用**中断接收**：

```c
// 开接收中断
USART_ITConfig(USART1, USART_IT_RXNE, ENABLE);
NVIC_EnableIRQ(USART1_IRQn);

void USART1_IRQHandler(void)
{
    if (USART_GetITStatus(USART1, USART_IT_RXNE) == SET)
    {
        uint8_t data = USART_ReceiveData(USART1);   // 读 DR 自动清标志
        // 把 data 丢进缓冲区，或者喂给状态机
    }
}
```

收到一堆字节以后，怎么知道哪几个字节是一条完整消息？这就是**数据包**要解决的问题。

**HEX 数据包**：包头 + 数据 + 包尾，都是十六进制字节。

```
0xFF  0x01 0x02 0x03  0xFE
包头   ← 数据 →      包尾
```

优点是解析快、可以直接传二进制。麻烦在于：如果数据里正好出现 `0xFF` 或 `0xFE`，接收方会误判成包头包尾，导致错位。解决办法要么固定包长（知道长度就不用靠包尾判断），要么选一个载荷里不会出现的值当包头。

**文本数据包**：包头包尾是特定字符，比如 `$` 和 `#`。

```
$123,456#      // 第一个数、第二个数
```

优点是不会和数据混淆、可读性好、长度灵活。缺点是解析慢，而且数字要自己从字符串转成数值（`atoi` 或者自己算）。

不管哪种，**解析都适合用状态机写**：

```c
// 状态：等包头 → 收数据 → 等包尾
uint8_t state = 0;

void Parse(uint8_t byte)
{
    static char buf[32];
    static uint8_t idx = 0;

    switch (state)
    {
    case 0:                     // 等包头
        if (byte == '$') { idx = 0; state = 1; }
        break;

    case 1:                     // 收数据
        if (byte == '#') { buf[idx] = '\0'; OnPacket(buf); state = 0; }
        else if (idx < sizeof(buf) - 1) { buf[idx++] = byte; }
        else { state = 0; }     // 超长，丢弃重来
        break;
    }
}
```

状态机的好处是：每来一个字节只做一次简单判断，不阻塞、不占内存、乱序或丢字节时能自己恢复。比「收完一整串再慢慢解析」稳得多。

### 5.8 接线：TX 接 RX

这是硬件上最爱出错的地方。串口是**交叉连接**：

```
USB-TTL 的 TX  →  单片机的 RX（PA10）
USB-TTL 的 RX  →  单片机的 TX（PA9）
USB-TTL 的 GND →  单片机的 GND
```

TX 接 TX 是收不到数据的。共地也必须接，不共地电平没有共同参考，读出来全是乱的。

### 5.9 这一章容易错的地方

1. **TX 没配成复用推挽**，串口助手收到乱码或什么都没。
2. **波特率不一致**，收到一堆问号或乱码。
3. **TX/RX 没交叉**，发得出去收不回来，或者根本收不到。
4. **忘了共地**。
5. **换行只写 `\n`**，打印成阶梯状。
6. **没勾 MicroLIB**，程序卡死在 printf。
7. **中断里直接做耗时处理**（比如在中断里 printf），容易丢字节甚至卡死。中断里只入队，处理放到主循环。

---

## 第 6 章 I2C 通信

I2C 是传感器最常用的接口。MPU6050、VL53L0X、OLED、EEPROM、温湿度模块，几乎都走这两根线。

它比串口复杂的地方在于：有地址、有应答、有时序约束。但只要把「起始 → 地址 → 数据 → 应答 → 停止」这条流水线记住，剩下的都是细节。

### 6.1 两根线，一个特点

- **SCL**（Serial Clock）：时钟线，由主机产生，用来同步每一位数据；
- **SDA**（Serial Data）：数据线，收发共用，所以是**半双工**。

I2C 的三个关键词：**同步、半双工、带应答**。

「同步」是指有时钟线，接收方按 SCL 的节拍采样，不像串口那样要靠波特率对齐。所以 I2C 的速率可以随主机调整，从 100 kHz 到 400 kHz 甚至更高。

「半双工」是指同一时刻只能一个方向传数据，SDA 要么被主机驱动，要么被从机驱动。

「带应答」是指每传 8 位，接收方要在第 9 个时钟回一个 ACK。这一点很重要——发送方知道对方到底收到没有。

I2C 通信的目的很实在：**读写外部芯片的寄存器**。每个从机有一组寄存器，每个寄存器有地址，主机通过「设备地址 + 寄存器地址」定位到具体的一格，然后读或写。

### 6.2 硬件：开漏 + 上拉

![I2C 总线连接与开漏输出](assets/ch06-01.png)

关键三条：

1. 所有设备的 SCL 接在一起，SDA 接在一起；
2. 每个设备的 SCL、SDA 都配成**开漏输出**；
3. SCL 和 SDA 各接一个**上拉电阻**，典型 4.7 kΩ。

为什么必须是开漏？回到第 1 章说的：开漏只能主动拉低，不能主动拉高。输出「1」的时候引脚是悬空的，靠上拉电阻把线拉高。

这样多个设备挂在一起时：

- 任何一个设备把线拉低，整条线就是低电平——这是「线与」；
- 没有设备拉低时，上拉电阻把线拉到高电平；
- 永远不会出现「A 输出高、B 输出低」的短路。

上拉电阻的取值是取舍：太小，拉低时灌电流大、功耗高；太大，上升沿变缓、高速时信号质量差。4.7 kΩ 是 100 kHz 下的通用值，跑 400 kHz 时常用 2.2 kΩ。

> 坑：很多模块板上自带 4.7 kΩ 上拉。如果你串了两三个模块，等效上拉变成 1.5 kΩ 左右，一般还行；但要是自己又加了上拉，可能电流过大。看模块原理图确认一下。

### 6.3 起始和停止条件

I2C 用 SDA 的特殊变化来表示「开始」和「结束」，而不是额外的信号线。

![起始位：SCL 高电平期间 SDA 下降沿](assets/ch06-02.png)

- **起始条件（START）**：SCL 为高电平时，SDA 从高变低。
- **停止条件（STOP）**：SCL 为高电平时，SDA 从低变高。

这引出了 I2C 最严格的规矩：**SCL 高电平期间，SDA 不允许变化**。因为高电平期间 SDA 的任何跳变都会被解释成起始或停止。

所以正常的传输节奏是：

```
SCL 低  →  SDA 放好数据（可以变）
SCL 高  →  SDA 保持不变（对方采样）
SCL 低  →  SDA 换下一位
```

### 6.4 一个字节怎么发

![发送一个字节的时序](assets/ch06-03.png)

发送 8 位，**高位（MSB）先行**：

1. SCL 拉低，主机把最高位放到 SDA 上；
2. SCL 拉高，从机在这个高电平期间读走这一位；
3. SCL 拉低，准备下一位；
4. 重复 8 次。

接收的时候方向反过来：

![接收一个字节的时序](assets/ch06-04.png)

SCL 低电平期间由从机放数据，主机在 SCL 高电平期间读。**主机接收前必须先释放 SDA**（写成 1 或切成输入），否则主机和从机同时驱动 SDA，电平会打架。

### 6.5 应答位 ACK

8 位数据之后是第 9 个时钟，专门用来回应答：

![应答位](assets/ch06-05.png)

分两种情况，容易混：

| 场合 | 谁驱动 SDA | 0 表示 | 1 表示 |
| --- | --- | --- | --- |
| 主机发完一个字节 | 从机拉低表示收到 | 应答（收到了） | 非应答（没收到/结束） |
| 主机收完一个字节 | 主机拉低表示要继续 | 应答（继续发） | 非应答（我收够了） |

记忆方法：**0 是「继续」，1 是「停」**。

读多个字节时，前 n-1 个字节主机回 ACK（继续），最后一个回 NACK（够了），然后发 STOP。如果最后一个也回 ACK，从机会以为你还要，继续往外吐数据。

### 6.6 7 位地址与读写位

每个从机有一个 7 位硬件地址（出厂定死，比如 MPU6050 是 `1101000`，VL53L0X 是 `0x29`）。

但总线上传的地址是 **8 位**：7 位地址左移一位，最低位填读写方向。

![寻址：7 位地址 + 读写位](assets/ch06-06.png)

```
写：(7位地址 << 1) | 0
读：(7位地址 << 1) | 1
```

举例：

| 芯片 | 7 位地址 | 写地址 | 读地址 |
| --- | --- | --- | --- |
| MPU6050（AD0=0） | 0x68 | 0xD0 | 0xD1 |
| VL53L0X | 0x29 | 0x52 | 0x53 |
| OLED（SSD1306） | 0x3C | 0x78 | 0x79 |

> 坑：网上代码有的用 7 位地址，有的用 8 位地址，抄的时候一定要看清楚。标准库的硬件 I2C 一般传 8 位（含读写位），很多软件 I2C 的驱动函数自己会左移，传 7 位就行。传错的表现是「发了地址没人应答」。

### 6.7 一次完整的读寄存器

以读 VL53L0X 的 0x14 寄存器为例，这是 I2C 最典型的「先写指针再读」：

```
S   0x52(W)  A   0x14  A   Sr  0x53(R)  A   data…  N   P
```

| 段 | 含义 |
| --- | --- |
| S | 起始 |
| 0x52 W | 设备地址 + 写方向 |
| A | 从机应答 |
| 0x14 | 要读的寄存器地址（寄存器指针） |
| Sr | **重复起始**（不发 STOP，保持总线占用） |
| 0x53 R | 同一设备地址 + 读方向 |
| data… | 从机往外吐数据，寄存器地址自动递增 |
| N | 最后一个字节回 NACK |
| P | 停止 |

为什么要先写一次？因为 **I2C 协议本身没有「读哪个寄存器」的概念**，它只会发设备地址。所以必须先以「写」的身份告诉芯片「我要从 0x14 开始」，再用重复起始切成「读」，芯片才知道从哪儿吐数据。

重复起始（Sr）和普通起始的区别：Sr 之前不发 STOP，总线一直被占着，别的设备插不进来。这样「定位 + 读取」是一个原子操作，不会被别的主机打断。

### 6.8 软件 I2C 还是硬件 I2C

STM32 有硬件 I2C 外设，但工程里用软件 I2C（用两个 GPIO 手动翻转）的比例很高。原因很实际：

| 对比项 | 硬件 I2C | 软件 I2C |
| --- | --- | --- |
| 原理 | 片内外设自动产生 START/STOP/时钟/应答 | CPU 翻转 GPIO，靠延时拼时序 |
| 引脚 | 固定复用引脚，重映射也有限 | 任意两个 GPIO，随便换 |
| CPU 占用 | 低，可以配中断和 DMA | 高，阻塞式延时 |
| 时序精度 | 严格，符合标准 | 受中断影响，高速不稳 |
| 速率 | 最高 400 kHz / 1 MHz | 一般 100 kHz 以内 |
| 多主机/仲裁 | 硬件支持 | 要自己写，很难稳 |
| 移植性 | 换芯片要重写 | 一份代码几乎所有 MCU 都能用 |
| 调试 | F1 的硬件 I2C 容易卡死、NACK 卡住 | 波形直观，好排查 |
| 适用 | 高速、多设备、量产 | 调试、引脚受限、低速设备 |

F1 系列的硬件 I2C 有个著名的毛病：总线被干扰或者从机没响应时，状态机会卡在某个事件上等，而 `while` 又没有超时，程序就死在那儿了。所以初学阶段用软件 I2C 更省心——出问题看波形就能定位。

软件 I2C 的核心就是几个小函数：

```c
void I2C_W_SCL(uint8_t BitValue)
{
    GPIO_WriteBit(GPIOB, GPIO_Pin_10, (BitAction)BitValue);
    Delay_us(10);          // 这里的延时决定速率
}

void I2C_W_SDA(uint8_t BitValue)
{
    GPIO_WriteBit(GPIOB, GPIO_Pin_11, (BitAction)BitValue);
    Delay_us(10);
}

uint8_t I2C_R_SDA(void)
{
    return GPIO_ReadInputDataBit(GPIOB, GPIO_Pin_11);
}

void I2C_Start(void)
{
    I2C_W_SDA(1);  I2C_W_SCL(1);   // 先都放开
    I2C_W_SDA(0);                  // SCL 高时 SDA 下降 → START
    I2C_W_SCL(0);
}

void I2C_Stop(void)
{
    I2C_W_SDA(0);  I2C_W_SCL(1);
    I2C_W_SDA(1);                  // SCL 高时 SDA 上升 → STOP
}

void I2C_SendByte(uint8_t Byte)
{
    for (uint8_t i = 0; i < 8; i++)
    {
        I2C_W_SDA(Byte & (0x80 >> i));   // 从最高位开始发
        I2C_W_SCL(1);
        I2C_W_SCL(0);
    }
}
```

`0x80 >> i` 这个写法要理解：`0x80` 是 `1000 0000`，右移 i 位就把「1」挪到第 i 个位置，再和 `Byte` 按位与，就能单独取出第 (7-i) 位。SPI 的软件实现也是同一招。

开漏模式下，写 1 就是「松手」，读引脚一直有效，不需要切换输入输出方向——这是开漏的另一个好处。

### 6.9 硬件 I2C 的事件机制

如果用硬件 I2C，绕不开「事件」这个概念。

事件本质上是**一组状态标志的组合**，告诉 CPU「现在走到哪一步了，该做什么」。

以主发送为例：

| 事件 | 含义 | 该做的事 |
| --- | --- | --- |
| EV5 | 起始条件已发出 | 写地址到 DR |
| EV6 | 地址已发出，收到 ACK | 开始写数据 |
| EV8 | 数据寄存器空 | 写下一个数据字节 |
| EV8_2 | 最后一个字节发完 | 发 STOP |
| EV9 | （10 位地址相关） | — |

对应代码就是一路 `while (I2C_CheckEvent(...) != SUCCESS);` 往下走。

参考手册里那张主发送器的事件序列图，把这几个事件和实际动作对应得很清楚：

![硬件 I2C 主发送器传送序列（事件与动作）](assets/ch06-07.png)

图里还标了两条注：EV5、EV6、EV9、EV8_1 和 EV8_2 会拉长 SCL 低电平，直到软件按顺序处理完；而 EV8 的处理必须在当前字节传输结束前完成。这解释了为什么硬件 I2C 的代码几乎都是「死等事件 → 立刻处理」的紧凑结构——中间插别的活就容易错过时机。

### 6.10 一定要有超时退出

上面那种 `while` 死等是最危险的写法：从机没接、从机坏了、总线被拉低锁死，程序就永远停在那儿。

![带超时的等待](assets/ch06-08.png)

```c
void MPU6050_WaitEvent(I2C_TypeDef *I2Cx, uint32_t I2C_EVENT)
{
    uint32_t TimeOut = 10000;

    while (I2C_CheckEvent(I2Cx, I2C_EVENT) != SUCCESS)
    {
        TimeOut--;
        if (TimeOut == 0)
        {
            break;      // 超时，退出，别把整个程序拖死
        }
    }
}
```

超时值要按实际情况定：太大了等于没有，太小了正常通信也会被判超时。

更好的做法是超时后不只退出，还要**记录错误、尝试复位总线**：

- 打印一句错误信息，方便定位是哪一步卡住；
- 发 9 个以上的 SCL 脉冲，把被从机拉住的 SDA 释放（总线恢复）；
- 必要时软件复位（`NVIC_SystemReset()`），从头再来。

> 坑：I2C 总线「死锁」的典型现象是 SDA 一直被拉低、SCL 也动不了。原因是主机在传输中途复位了，从机还在等下一个时钟。手动打 9 个 SCL 时钟通常能解开。

### 6.11 这一章容易错的地方

1. **地址用错位数**（7 位 vs 8 位），发了没人应答。
2. **忘了上拉电阻**，或者模块已经带了又加了一个。
3. **SCL 高电平期间改 SDA**，被误判成起始/停止。
4. **读数据前没释放 SDA**，主机从机同时驱动，电平打架。
5. **最后一个字节回了 ACK**，从机继续吐数据。
6. **`while` 死等没有超时**，一个坏模块拖死整个程序。
7. **软件 I2C 的延时太短**，逻辑分析仪上看波形上升沿很缓，400 kHz 跑不动。

---

## 第 7 章 SPI 通信

SPI 是 I2C 的「快枪手」：四根线，没有地址、没有应答、没有仲裁，全双工，速度可以到几十 MHz。代价是每多一个从机就多一根片选线。

显示屏、FLASH、SD 卡、无线模块，基本都是 SPI。

### 7.1 四根线

| 线 | 全称 | 方向 | 作用 |
| --- | --- | --- | --- |
| SCK | Serial Clock | 主机 → 从机 | 时钟，决定每一位的节拍 |
| MOSI | Master Out Slave In | 主机 → 从机 | 主机发、从机收 |
| MISO | Master In Slave Out | 从机 → 主机 | 从机发、主机收 |
| SS / CS / NSS | Slave Select | 主机 → 从机 | 片选，低电平选中 |

和 I2C 最大的三个区别：

1. **没有应答机制**。发出去就发出去了，对方收到没有主机不知道。
2. **全双工**。发一位的同时也在收一位，所以 SPI 的收发是同一个动作——叫「交换」更准确。
3. **靠片选选设备**，不靠地址。每个从机独占一根 SS 线。

### 7.2 多个从机怎么接

![SPI 多从机连接](assets/ch07-01.png)

SCK、MOSI、MISO 全部并联，只有 SS 各自独立。主机想跟谁说话，就把谁的 SS 拉低，其余保持高电平。

高电平时从机的 MISO 处于**高阻态**（相当于断开），所以多个从机的 MISO 并在一起也不会打架。这一点很重要——如果从机不释放 MISO，几个从机同时输出，线上的电平就乱了。

引脚模式：

- 主机的 SCK、MOSI、SS：**推挽输出**（或复用推挽）；
- 主机的 MISO：**浮空输入或上拉输入**；
- 从机反过来。

> 坑：SS 一定要用软件控制，别让硬件自动管理。硬件 NSS 在某些配置下会在每帧之间自动拉高，导致连续传输被打断。CubeMX 里把 NSS 设成 `Software`，自己用 `HAL_GPIO_WritePin` 控制。

### 7.3 本质是两个移位寄存器在换数据

这是理解 SPI 最关键的一张图：

![主从移位寄存器交换数据](assets/ch07-02.png)

主机和从机各有一个 8 位移位寄存器，用同一根 SCK 驱动，首尾相连成一个 16 位的环：

- 主机把自己的最高位从 MOSI 推出去，从机的最低位从 MISO 推进来；
- 一个时钟后，主机寄存器左移一位，从机也左移一位；
- 8 个时钟后，两个寄存器的内容正好完全交换。

所以 SPI 的「发送」和「接收」是同一个动作。哪怕你只想读一个字节，也得发一个字节出去（发什么无所谓，通常是 0xFF 或 0x00）。

从机的移位寄存器是「环形」的，图里那圈箭头就是这个意思。所以主机发什么，从机就收到什么；从机原来存什么，主机就收到什么。

### 7.4 四种时钟模式

SPI 有 CPOL（时钟极性）和 CPHA（时钟相位）两个参数，组合出 4 种模式：

![SPI 的 4 种时钟模式](assets/ch07-04.png)

| 模式 | CPOL | CPHA | 空闲电平 | 采样时刻 |
| --- | --- | --- | --- | --- |
| Mode 0 | 0 | 0 | 低 | 第 1 个边沿（上升沿） |
| Mode 1 | 0 | 1 | 低 | 第 2 个边沿（下降沿） |
| Mode 2 | 1 | 0 | 高 | 第 1 个边沿（下降沿） |
| Mode 3 | 1 | 1 | 高 | 第 2 个边沿（上升沿） |

- **CPOL**：空闲时 SCK 是高还是低；
- **CPHA**：在第一个边沿采样还是第二个边沿采样。

最常用的是 **Mode 0** 和 **Mode 3**。具体用哪个由从机手册决定，配错了读出来全是 0x00 或 0xFF。

> 坑：Mode 0 和 Mode 3 的波形看起来很像（都是上升沿采样），区别只在空闲电平。有些芯片两种都兼容，有些只认一种。读不到数据时，先换模式试试。

### 7.5 起始与结束

SPI 没有专门的起始位，靠 SS 的电平表示：

![SS 的起始条件与终止条件](assets/ch07-03.png)

- **起始**：SS 从高变低，从机被选中，开始监听 SCK；
- **终止**：SS 从低变高，从机释放总线。

一帧数据必须在 SS 为低的整个期间完成。中途拉高 SS，从机会认为这次传输结束了。

![选中从机后的数据传输](assets/ch07-05.png)

图里能看到：SS 拉低之后，8 个 SCK 脉冲对应 8 位数据，然后 SS 拉高。中间如果有多字节，SS 保持低电平不断开也可以——具体看从机是否支持连续传输。

### 7.6 连续传输与非连续传输

这个问题在调高速 SPI 时很关键。

![硬件 SPI 的内部结构](assets/ch07-06.png)

硬件 SPI 里有 TDR（发送数据寄存器）、移位寄存器、RDR（接收数据寄存器）。

- CPU 写 TDR，数据整体转入移位寄存器的那一刻，置 **TXE**（发送寄存器空）标志；
- 移位寄存器收满一帧，整体转入 RDR 的那一刻，置 **RXNE**（接收寄存器非空）标志。

**连续传输**：在第一个字节还没发完时，就把第二个字节写进 TDR。这样移位寄存器一空就立刻有数据接上，字节之间 SCK 不中断，**BSY 位全程为 1**。

**非连续传输**：等第一个字节完全发完（BSY 清零）才写下一个。字节之间 SCK 会停一下，出现空隙，BSY 在每个字节之间变 0。

大部分从机都能接受非连续传输，但有些高速器件（比如某些 ADC、SD 卡）要求时钟连续，中间断了就会丢帧或报错。这时候必须用连续传输，或者干脆上 DMA。

### 7.7 软件 SPI

和软件 I2C 一样的思路，四个 GPIO 手动翻转：

```c
void MySPI_W_SS(uint8_t BitValue)
{
    GPIO_WriteBit(GPIOA, GPIO_Pin_4, (BitAction)BitValue);
}

void MySPI_W_SCK(uint8_t BitValue)
{
    GPIO_WriteBit(GPIOA, GPIO_Pin_5, (BitAction)BitValue);
}

void MySPI_W_MOSI(uint8_t BitValue)
{
    GPIO_WriteBit(GPIOA, GPIO_Pin_7, (BitAction)BitValue);
}

uint8_t MySPI_R_MISO(void)
{
    return GPIO_ReadInputDataBit(GPIOA, GPIO_Pin_6);
}

void MySPI_Start(void)  { MySPI_W_SS(0); }
void MySPI_Stop(void)   { MySPI_W_SS(1); }

// 交换一个字节：发出去的同时收回来
uint8_t MySPI_SwapByte(uint8_t ByteSend)
{
    uint8_t i, ByteReceive = 0x00;

    for (i = 0; i < 8; i++)
    {
        MySPI_W_MOSI(ByteSend & (0x80 >> i));   // 放好这一位
        MySPI_W_SCK(1);                          // 从机在上升沿采样
        if (MySPI_R_MISO() == 1)
        {
            ByteReceive |= (0x80 >> i);          // 收到 1，把对应位拼上
        }
        MySPI_W_SCK(0);
    }

    return ByteReceive;
}
```

`0x80 >> i` 和 I2C 那章是同一招：`0x80` 是 `1000 0000`，右移 i 位就单独取出了第 (7-i) 位。发送时用它决定 MOSI 放 0 还是 1，接收时用它决定往哪个位置拼 1。

注意这个函数是**一边发一边收**的。读数据时，参数传 `0xFF`（发全 1，MISO 上是从机在说话），返回值才是你要的字节。

### 7.8 FLASH 芯片的读写规矩

以 W25Q 系列（W25Q64、W25Q128）为例，这是 SPI 最典型的从机，也最能说明「SPI 只是搬字节，规矩在芯片那边」。

**存储结构**：

```
块（Block，64KB） → 扇区（Sector，4KB） → 页（Page，256B）
```

**指令码 + 数据**：从机自带一套指令集，主机先发一个字节的指令码，再发参数或数据。

| 指令 | 码 | 作用 |
| --- | --- | --- |
| 写使能 | 0x06 | 每次写之前必须发 |
| 读状态寄存器 | 0x05 | 看 BUSY 位 |
| 读数据 | 0x03 | 地址 + 连续读 |
| 页编程 | 0x02 | 地址 + 最多 256 字节 |
| 扇区擦除 | 0x20 | 4KB |

**三条铁律**：

1. **写之前必须发「写使能」**。每次写操作前都要发一次，写完自动失效。
2. **写之前必须擦除**。FLASH 的位只能从 1 变 0，擦除是把整片变回 1。所以「写入」实际是「擦成 1，再把需要的位清 0」。
3. **擦除的最小单位是扇区（4KB）**。哪怕你只想改一个字节，也得把整个 4KB 扇区擦掉重写——这是 FLASH 用起来最需要设计的地方。

还有两个细节：

- **页内写**：一次页编程最多 256 字节，超过 256 会绕回页首**覆盖**已写的数据，不是顺延到下一页。
- **忙状态**：写完（或者擦除）之后芯片进入 BUSY，此时除了读状态寄存器，其他指令都不响应。写完要轮询 BUSY 位，等它清零再操作。

```c
void W25Q64_WriteEnable(void)
{
    MySPI_Start();
    MySPI_SwapByte(0x06);
    MySPI_Stop();
}

void W25Q64_WaitBusy(void)
{
    uint8_t status;
    do {
        MySPI_Start();
        MySPI_SwapByte(0x05);        // 读状态寄存器
        status = MySPI_SwapByte(0xFF);
        MySPI_Stop();
    } while (status & 0x01);         // bit0 是 BUSY
}
```

> 坑：写完不等待 BUSY 就发下一条指令，会被芯片忽略，表现是「有时能写进去，有时写不进去」。这种偶发问题最难查，养成写完必等 BUSY 的习惯。

### 7.9 这一章容易错的地方

1. **时钟模式配错**（Mode 0 / Mode 3），读回全 0 或全 FF。
2. **忘了拉低 SS**，从机根本没被选中。
3. **SS 用硬件自动管理**，连续传输被打断。
4. **MISO 配成推挽输出**，和从机抢线。
5. **写 FLASH 前没发写使能**，或者没擦除。
6. **写 FLASH 没等 BUSY**，偶发丢数据。
7. **一页写超过 256 字节**，绕回页首把前面的数据覆盖了。

---

## 第 8 章 DMA 直接存储器访问

前几章的数据搬运都是 CPU 亲自动手：读 ADC 结果、写串口寄存器、把数组往显存里塞。这些活很机械，但很费时间——CPU 每搬一个字节都要经历「取指、读、写」几步。

DMA（Direct Memory Access，直接存储器访问）就是专门干这个的搬运工。配好之后，数据从 A 到 B 全由硬件完成，CPU 只需要在开始时说一句「开始搬」，结束时收个通知。

### 8.1 一句话理解 DMA

```
没有 DMA：  外设 → CPU 读 → CPU 写 → 内存     （CPU 全程参与）
有了 DMA：  外设 ←────── DMA ──────→ 内存     （CPU 去干别的）
```

DMA 有自己的总线（在 F103 上是 AHB），它和 CPU 争总线但不占 CPU 的指令周期。所以 DMA 搬数据的同时，CPU 可以算 PID、刷屏幕、跑状态机。

### 8.2 三个关键概念

**通道（Channel）**

DMA1 有 7 个通道，DMA2 有 5 个。每个通道只能接固定的几个外设请求，不能随便连。比如：

| 通道 | 常见请求 |
| --- | --- |
| DMA1_Channel1 | ADC1 |
| DMA1_Channel2/3 | SPI1_RX / SPI1_TX |
| DMA1_Channel4/5 | USART1_TX / USART1_RX |
| DMA1_Channel6/7 | I2C1_TX / I2C1_RX |

选通道是硬性的，用 CubeMX 配的时候它会自动帮你选好。

**触发源：硬件触发 vs 软件触发**

这是两个完全不同的场景：

- **外设 → 存储器**：用**硬件触发**。ADC 转换完成、串口收到一个字节，外设自己发一个 DMA 请求，DMA 才动一下。你没法预测它什么时候来，所以只能让硬件叫。
- **存储器 → 存储器**：用**软件触发**。没有外设发请求，就得软件置位启动，DMA 一口气搬完。

这条区别在做项目时很实用：往 OLED 显存里刷一整屏字库，是内存到内存，软件触发一次搬完；读 ADC 多通道，是外设到内存，靠 ADC 每个转换结束触发。

**地址自增**

- **外设地址一般不自增**：ADC 的数据寄存器只有一个地址（`&ADC1->DR`），每次都是往同一个地方读/写。
- **内存地址一般自增**：数组的每个元素地址不同，要一个个往后走。

配反了会出现「所有数据都堆在数组第一个元素」或者「从外设的地址一路往后读，读到乱码」这种怪现象。

### 8.3 配置流程

以「ADC 多通道 → 内存数组」为例：

```c
void MyDMA_Init(uint32_t AddrA, uint32_t AddrB, uint16_t Size)
{
    DMA_InitTypeDef DMA_InitStructure;

    RCC_AHBPeriphClockCmd(RCC_AHBPeriph_DMA1, ENABLE);   // DMA 挂在 AHB 上

    DMA_InitStructure.DMA_PeripheralBaseAddr = AddrA;    // 外设地址（源）
    DMA_InitStructure.DMA_MemoryBaseAddr     = AddrB;    // 内存地址（目的）
    DMA_InitStructure.DMA_DIR                = DMA_DIR_PeripheralSRC;  // 外设是源
    DMA_InitStructure.DMA_BufferSize         = Size;     // 传输个数
    DMA_InitStructure.DMA_PeripheralInc      = DMA_PeripheralInc_Disable;  // 外设不自增
    DMA_InitStructure.DMA_MemoryInc          = DMA_MemoryInc_Enable;       // 内存自增
    DMA_InitStructure.DMA_PeripheralDataSize = DMA_PeripheralDataSize_HalfWord;
    DMA_InitStructure.DMA_MemoryDataSize     = DMA_MemoryDataSize_HalfWord;
    DMA_InitStructure.DMA_Mode               = DMA_Mode_Normal;   // 单次
    DMA_InitStructure.DMA_Priority           = DMA_Priority_Medium;
    DMA_InitStructure.DMA_M2M                = DMA_M2M_Disable;   // 不是内存到内存

    DMA_Init(DMA1_Channel1, &DMA_InitStructure);
    DMA_Cmd(DMA1_Channel1, ENABLE);
}
```

几个参数要对着看：

| 参数 | 含义 | 常取值 |
| --- | --- | --- |
| `DMA_DIR` | 谁是源 | 外设→内存用 `PeripheralSRC`，反过来用 `PeripheralDST` |
| `DMA_PeripheralInc` | 外设地址是否递增 | 基本都是 Disable |
| `DMA_MemoryInc` | 内存地址是否递增 | 数组就 Enable，单个变量就 Disable |
| `DMA_PeripheralDataSize` | 外设数据宽度 | 按外设寄存器位宽，ADC 用 HalfWord |
| `DMA_Mode` | Normal / Circular | 一次性用 Normal，循环采集用 Circular |
| `DMA_M2M` | 是否内存到内存 | 只有软触发拷贝才 Enable |

**Normal 和 Circular 的区别**：

- **Normal**：搬完 `BufferSize` 个就停，计数器归零，要重新 `DMA_Cmd` 才能再搬。
- **Circular**：搬完自动重装计数器，周而复始。ADC 连续采集必须用这个。

### 8.4 和串口配合

串口发送是最常见的 DMA 用法。传统写法：

```c
// 阻塞式：一个字节一个字节等
for (i = 0; i < len; i++) {
    USART_SendData(USART1, buf[i]);
    while (USART_GetFlagStatus(USART1, USART_FLAG_TXE) == RESET);
}
```

发 100 个字节要等 100 次，波特率低的时候 CPU 全耗在这儿了。换成 DMA：

```c
DMA_InitStructure.DMA_PeripheralBaseAddr = (uint32_t)&USART1->DR;
DMA_InitStructure.DMA_MemoryBaseAddr     = (uint32_t)buf;
DMA_InitStructure.DMA_DIR                = DMA_DIR_PeripheralDST;  // 内存→外设
DMA_InitStructure.DMA_BufferSize         = len;
DMA_InitStructure.DMA_PeripheralInc      = DMA_PeripheralInc_Disable;
DMA_InitStructure.DMA_MemoryInc          = DMA_MemoryInc_Enable;
DMA_InitStructure.DMA_PeripheralDataSize = DMA_PeripheralDataSize_Byte;
DMA_InitStructure.DMA_MemoryDataSize     = DMA_MemoryDataSize_Byte;
DMA_InitStructure.DMA_Mode               = DMA_Mode_Normal;
DMA_Init(DMA1_Channel4, &DMA_InitStructure);

USART_DMACmd(USART1, USART_DMAReq_Tx, ENABLE);
DMA_Cmd(DMA1_Channel4, ENABLE);      // 启动，然后 CPU 就可以走了
```

发完会有传输完成中断（TC），在中断里把缓冲区的标志清一下就行。

> 坑：DMA 发完不代表数据已经从线上出去了，只是全部塞进了串口的移位寄存器。如果是 RS485 半双工，要等 `USART_FLAG_TC`（发送完成）再切方向，否则最后一个字节被截断。

### 8.5 指针和 const 的两个细节

**`&aa` 是指针，要强制转成 `uint32_t`**

DMA 的地址参数类型是 `uint32_t`，而 `&aa` 是 `uint32_t *`。直接传会报警告（有些编译器直接报错），要显式转换：

```c
uint8_t aa = 0x66;

DMA_Init((uint32_t)&aa, ...);              // 正确：取地址再转成整数
OLED_ShowHexNum(2, 1, (uint32_t)&aa, 8);   // 把地址本身当数字显示出来
```

第二行是个很实用的小技巧：把变量的地址打到屏幕上，能确认「DMA 到底写到哪去了」。

**`const` 让数组进 FLASH**

```c
// 不加 const：数组放在 SRAM 里，占 RAM，上电还要一个个赋初值
uint8_t OLED_F8x16[16] = {0x00, 0x00, ...};

// 加 const：变成常量，编译器直接放进 FLASH，不占 SRAM
const uint8_t OLED_F8x16[16] = {0x00, 0x00, ...};
```

字库、查找表这种东西动辄几 KB、几十 KB，全放 SRAM 的话 F103C8T6 那 20 KB 很快就满了。加 `const` 之后它们留在 FLASH 里，只读不占 RAM。

注意 DMA 从这个数组往外搬是可以的（FLASH 到外设），但 DMA 不能往 `const` 数组里写——它在 FLASH 里，写不进去。

### 8.6 查找表：用空间换时间

DMA 那一章提到「查找表或字库」，这是嵌入式中很常用的优化思路。

假设要算 `sin(x)` 或者做数字滤波，每次调用数学库都要几十个周期。如果精度要求不高，可以事先把结果算好存成表，运行的时候直接查：

```c
const uint16_t sin_table[64] = { 0, 100, 200, ... };   // 放 FLASH

uint16_t value = sin_table[index & 0x3F];              // 一次数组访问
```

代价是占几 KB FLASH，收益是省下大量计算时间。在 72 MHz 的芯片上跑电机控制，这种交换经常是值得的。

### 8.7 这一章容易错的地方

1. **DMA 时钟没开**（在 AHB 上，不是 APB）。
2. **通道选错**，请求根本连不上外设。
3. **地址自增配反**，数据全堆在一个位置。
4. **数据宽度不匹配**（外设 HalfWord、内存 Byte），拼出来的数是错的。
5. **Normal 模式当循环用**，只搬了一次就停了。
6. **DMA 和 CPU 同时写同一块内存**，数据被覆盖且很难查。
7. **`const` 数组拿去当 DMA 目标**，写不进去。

---

## 第 9 章 正交编码器与测频测周

做小车必然遇到两个问题：**轮子转多快、朝哪个方向转**，以及**某个信号频率是多少**。前者靠编码器，后者靠测频或测周。

这两件事看着不相关，但底子是同一个：定时器怎么数外部来的脉冲。

### 9.1 增量式编码器的 A/B 相

编码器盘上有一圈透光槽，两组光电对管错开 1/4 个槽距安装，输出两路方波，相位差 90°：

![正交编码器的正转与反转](assets/ch09-01.png)

- **正转**：A 相比 B 相**超前** 90°（先 A 后 B）；
- **反转**：B 相比 A 相超前 90°（先 B 后 A）。

单看一路方波，只能知道「转了几个格子」；两路一起看，才能知道「往哪转」。判断方法就是看边沿到来时，另一相是什么电平：

| 边沿 | 正转时另一相 | 反转时另一相 |
| --- | --- | --- |
| A 相上升沿 ↑ | B 相低电平 | B 相高电平 |
| A 相下降沿 ↓ | B 相高电平 | B 相低电平 |
| B 相上升沿 ↑ | A 相高电平 | A 相低电平 |
| B 相下降沿 ↓ | A 相低电平 | A 相高电平 |

这四行不用背。记住「正转先 A 后 B」这一句，其余可以现场推。

### 9.2 定时器的编码器接口模式

如果靠外部中断一个个数边沿，电机一转快，中断就爆了——1 万转/分的电机，编码器 500 线，四倍频后一秒几百万个中断，CPU 根本扛不住。

所以 STM32 的定时器内置了**编码器接口模式**：A 相进 CH1、B 相进 CH2，硬件根据两相的相位关系自动给 CNT 加 1 或减 1。CPU 只需要隔一段时间读一次 CNT，中间完全不用管。

```c
// 标准库：TIM3 编码器模式
TIM_EncoderInterfaceConfig(TIM3, TIM_EncoderMode_TI12,
                           TIM_ICPolarity_Rising, TIM_ICPolarity_Rising);
TIM_SetCounter(TIM3, 0);
TIM_Cmd(TIM3, ENABLE);
```

CubeMX 里更简单，把 Combined Channels 设成 Encoder Mode 就行，通道 1、2 会自动配好：

![CubeMX 的编码器模式配置](assets/ch09-03.png)

图下方会显示 `Channel1: Input Capture direct mode`、`Channel2: Input Capture direct mode` 和 `Encoder Mode`。**所有支持编码器模式的定时器都是固定用 CH1 和 CH2 的**，不能换通道。

**三种计数模式**：

| 模式 | 计数方式 | 分辨率 |
| --- | --- | --- |
| TI1（只数 A 相边沿） | A 相每个边沿加/减 1 | ×2 |
| TI2（只数 B 相边沿） | B 相每个边沿加/减 1 | ×2 |
| **TI12（两相都数）** | A、B 的每个边沿都加/减 1 | **×4** |

TI12 是四倍频，分辨率最高，也是最常用的。500 线的编码器用 TI12，转一圈 CNT 变化 2000。

### 9.3 方向和转速怎么读

**方向不用自己算**，定时器的 DIR 位（`TIMx->CR1` 的 bit4）由硬件维护：

```c
if ((TIM3->CR1 & TIM_CR1_DIR) != 0)   // DIR = 1 表示向下计数 = 反转
{
    speedData.rpm_l = -speedData.rpm_l;   // 转速取负
}
```

![用 DIR 位判断方向](assets/ch09-04.png)

硬件识别到相位顺序反过来时，会自动把计数方向改成向下，CNT 就往下减。所以读出来的 CNT 增量本身带符号，DIR 位只是把这个符号显式告诉你。

**转速计算**：

```c
// 每 10 ms 采一次（TIM3 定时中断里）
int16_t cnt = TIM_GetCounter(TIM3);   // 这 10ms 内 CNT 的变化
TIM_SetCounter(TIM3, 0);              // 清零，为下一段准备

// 转/分 = 计数 / 每圈计数 / 时间(分)
float rpm = (float)cnt / 2000.0f / (0.01f / 60.0f);
```

`2000` 是「编码器线数 × 4」。换成 1000 线编码器就是 4000。这个数一定要对着编码器手册算，写错了转速就整体偏差一个系数，PID 怎么调都不对。

> 坑：CNT 是 16 位的，正反转来回振荡时会在 0 和 65535 之间跳变。直接读增量可能得到「跳了好几万」的怪值。稳妥做法是让 CNT 在 0~65535 里自由跑，用 `(int16_t)(now - last)` 算差值——有符号整数的溢出回绕刚好能正确处理。

### 9.4 测频法与测周法

现在换个问题：给你一个未知频率的信号，怎么测出它的频率 fx？

![测频法与测周法的波形](assets/ch09-02.png)

**测频法**：开一个固定长度的「闸门时间」T，在这段时间里数信号上升沿的个数 N。

```
fx = N / T
```

**测周法**：用已知频率 fc 的标准时钟，去数「信号一个周期内有多少个时钟」。

```
fx = fc / N
```

两种方法互补，各有各的适用区：

| | 测频法 | 测周法 |
| --- | --- | --- |
| 原理 | 固定时间，数脉冲 | 固定脉冲，数时间 |
| 适合 | **高频**信号 | **低频**信号 |
| 更新时间 | 慢（要等满一个闸门） | 快（一个周期就出结果） |
| 误差来源 | 计数的 ±1 | 计时的 ±1 |
| 低频表现 | N 太小，±1 的相对误差大 | 一个周期很长，时钟数得多，准 |
| 高频表现 | N 很大，相对误差小 | 一个周期太短，时钟数不够，波动大 |

道理很直白：**谁的计数值大，谁就准**。高频信号在固定时间里脉冲多，适合数脉冲；低频信号在固定脉冲里时间长，适合数时间。

### 9.5 中界频率

两种方法都有 ±1 个计数的量化误差，那么分界点在哪？

设闸门时间 T、标准时钟 fc。测频法的相对误差约为 `1/N = 1/(fx·T)`，测周法的相对误差约为 `1/N = fx/fc`。让两个误差相等：

```
1 / (fx·T) = fx / fc
→ fx² = fc / T
→ fm = √(fc / T)
```

这就是**中界频率**：

```
被测频率 fx > fm  →  用测频法
被测频率 fx < fm  →  用测周法
```

举例：fc = 1 MHz，闸门 T = 1 s，则 fm = √(10⁶) = 1000 Hz。测 10 kHz 用测频法，测 50 Hz 用测周法，正好在 1 kHz 附近随便用哪个。

### 9.6 用输入捕获实现测周

「数一个周期内有几个标准时钟」这件事，用定时器的**输入捕获**做最自然：捕获两次上升沿的时刻，相减就是周期。

```c
// 通道 1 上升沿捕获
HAL_TIM_IC_Start(&htim2, TIM_CHANNEL_1);

// 第一次捕获：记录起点
// 第二次捕获：读出差值
uint16_t ccr1 = __HAL_TIM_GET_COMPARE(&htim2, TIM_CHANNEL_1);
uint16_t ccr2 = __HAL_TIM_GET_COMPARE(&htim2, TIM_CHANNEL_1);
```

捕获的原理是：边沿到来的一瞬间，硬件把当前的 CNT 值**锁存**进 CCR 寄存器，软件什么时候去读都行，不会错过。这就是「拍照」的比喻——事件发生的瞬间把计数值定格下来。

STM32 的定时器还有个「从机复位模式」，可以让测量更省事：把定时器配成从机，监听外部触发源，第一个上升沿到来时 CNT 自动清零。这样一个周期结束时，CCR 里直接就是周期值，不用做减法。

设成 TIM1 为从机复位模式、监听 TIM3 的 PWM 输出，就能自己测自己的 PWM：

- CC1 设上升沿捕获 → 测周期
- CC2 设下降沿捕获 → 测高电平时间
- 占空比 = 高电平时间 / 周期

这种「自己发自己测」的做法在调 PWM 的时候很好用，可以直接把测量结果打到串口上验证配置对不对。

### 9.7 DWT：内核自带的微秒计时器

主循环里想精确知道「两点之间过了多少微秒」，普通定时器要么精度不够，要么占用一个外设。Cortex-M3 内核里其实自带一个周期计数器 **DWT->CYCCNT**，数的是 CPU 时钟周期，精度到纳秒级。

```c
void DWT_Init(void)
{
    CoreDebug->DEMCR |= CoreDebug_DEMCR_TRCENA_Msk;  // 使能跟踪
    DWT->CYCCNT = 0;                                  // 清零
    DWT->CTRL |= DWT_CTRL_CYCCNTENA_Msk;              // 开启周期计数
}

uint32_t DWT_GetUs(void)
{
    return DWT->CYCCNT / 72;      // 72MHz 下一个周期约 1/72 微秒
}
```

用它是为了算 MPU6050 两次读数之间的真实间隔 Δt。姿态解算里积分要用 `角速度 × Δt`，如果 Δt 靠「以为循环是 10 ms」来估，实际抖动会让积分误差累积，yaw 角慢慢漂。用 DWT 拿到真实间隔，误差就小得多。

### 9.8 这一章容易错的地方

1. **每圈计数算错**（线数 × 4 还是 × 2），转速整体偏一个系数。
2. **CNT 溢出没处理**，正反转振荡时读出巨大增量。
3. **编码器 A/B 相接反**，正转读成反转，PID 变成正反馈，电机直接飞车。
4. **不分场合用测频法**测低频信号，读数一直在跳。
5. **测周法不处理溢出**，低频信号周期超过 CNT 满量程，算出来的频率完全错。

---

## 第 10 章 MPU6050 六轴传感器

MPU6050 是小车项目里最常见的姿态传感器：三轴加速度计 + 三轴陀螺仪，I2C 接口，十几块钱一个模块。

它的难点不在读数据（I2C 读寄存器而已），而在**怎么把读到的数变成能用的角度**。

### 10.1 加速度计和陀螺仪，互补的一对

| | 加速度计 | 陀螺仪 |
| --- | --- | --- |
| 测什么 | 三轴加速度（含重力） | 三轴角速度 |
| 静态表现 | **稳**：静止时靠重力方向能算出倾角 | **不稳**：静止有零漂，积分会漂走 |
| 动态表现 | **不稳**：运动时的加速度会混进来，误判成倾斜 | **稳**：短时间内角速度积分很准 |

一句话概括：**加速度计长期准、短期乱；陀螺仪短期准、长期漂**。

所以实际做法是把两者融合：

```
角度 = α × (上一角度 + 陀螺仪角速度 × Δt) + (1-α) × 加速度计算出的角度
```

这就是**互补滤波**，`α` 一般取 0.95~0.98。陀螺仪负责快速响应，加速度计负责把长期漂移拉回来。更讲究的用卡尔曼滤波，但互补滤波在小车上已经够用了。

### 10.2 关键参数

| 项目 | 说明 |
| --- | --- |
| 内部 ADC | 16 位，量化范围 -32768 ~ 32767 |
| 加速度量程 | ±2g / ±4g / ±8g / ±16g 可选 |
| 陀螺仪量程 | ±250 / ±500 / ±1000 / ±2000 °/s 可选 |
| 可配项 | 数字低通滤波器、时钟源、采样分频 |
| 采样率 | 最高 1 kHz（陀螺仪） |

**量程越小，分辨率越高**。±2g 时 1 个 LSB = 2g/32768 ≈ 0.06 mg；±16g 时 1 个 LSB = 16g/32768 ≈ 0.49 mg。但量程小了容易饱和——摔一下或者急加速，读数就顶到 32767 不动了。

小车项目一般选 ±2g 和 ±500°/s：小车加速度不大，2g 够用；转向角速度也不会超过 500°/s，超了说明车在打转，那已经失控了。

**换算公式**：

```
加速度(g) = 原始值 / 32768 × 量程
角速度(°/s) = 原始值 / 32768 × 量程
```

比如量程 ±2g 时读到 16384，就是 16384/32768×2 = 1 g。

### 10.3 从机地址

MPU6050 的地址由 AD0 引脚决定：

```
AD0 = 0  →  7 位地址 1101000 = 0x68
AD0 = 1  →  7 位地址 1101001 = 0x69
```

模块上 AD0 一般默认接地，所以是 0x68。左移一位补读写位：

```
写：0x68 << 1 | 0 = 0xD0
读：0x68 << 1 | 1 = 0xD1
```

### 10.4 读数据：一次连读 14 个字节

加速度和角速度一共 6 个轴，每个轴 16 位，从 0x3B 到 0x48 连续排列。I2C 的寄存器地址会**自动递增**，所以不用一个地址一个地址地读——发一次起始地址，然后一直收就行。

```c
// 从 0x3B 开始连读 14 个字节
uint8_t buf[14];

I2C_Start();
I2C_SendByte(0xD0);            // 写地址
I2C_ReceiveAck();
I2C_SendByte(0x3B);            // 起始寄存器
I2C_ReceiveAck();

I2C_Start();                   // 重复起始，切读
I2C_SendByte(0xD1);            // 读地址
I2C_ReceiveAck();

for (i = 0; i < 14; i++)
{
    buf[i] = I2C_ReceiveByte();
    I2C_SendAck(i == 13 ? 1 : 0);   // 最后一个回 NACK
}
I2C_Stop();
```

这个「for 循环 + 数组」的写法，是我在项目里印象最深的一处优化：

![用循环连读 14 个字节](assets/ch10-01.png)

一开始我是每个轴单独读一次，六次 I2C 事务，中间还要做地址切换。后来发现寄存器地址自增这个特性，改成一次连读 14 字节，**读取时间缩短了一大半**。省下来的时间留给了姿态解算，角度明显更跟手。

这个道理值得记住：**传感器的误差不只来自精度，还来自「采样时刻不一致」**。六个轴分六次读，读第一个轴和读第六个轴之间隔了几百微秒，车已经在转了，拼出来的姿态就是错位的。一次连读，六个轴基本是同一时刻的数据。

### 10.5 零偏标定：不标定就一定会漂

陀螺仪在静止时输出的不是 0，而是一个几百 LSB 的固定值，叫**零偏（bias）**。这个偏差如果不减掉，积分出来的角度会一直朝一个方向漂——车明明没动，yaw 却在慢慢转。

标定的方法很朴素：静止状态下采一批数据，求平均。

![静止零偏标定](assets/ch10-02.png)

```c
void MPU6050_Calibrate(uint16_t number)
{
    float sx = 0.0f, sy = 0.0f, sz = 0.0f;
    uint16_t i;

    for (i = 0; i < number; i++)
    {
        MPU6050_GetData();       // 读一次
        sx += gx;  sy += gy;  sz += gz;
        HAL_Delay(4);            // 每次间隔 4ms
    }

    gyro_bias[0] = sx / (float)number;
    gyro_bias[1] = sy / (float)number;
    gyro_bias[2] = sz / (float)number;
}
```

采集 500 次、每次隔 4 ms，总共 2 秒。次数多一点更稳，但项目验收时间紧张，2 秒已经是能接受的极限——我们那次四道题各标定一次，光等标定就花了 8 秒以上。

**标定必须在静止时做**。如果车在动、或者手在抖，标定出来的「零偏」里混进了真实运动，后面全程都是歪的。

### 10.6 静止检测与缓慢修正

标定一次不够。温度变化会让零偏慢慢变，跑十几分钟车，yaw 又开始漂。

所以再加一层：**运行中检测静止，静止时缓慢修正零偏**。

```c
/* 静止判断：角速度都很小，且合加速度 ≈ 1g */
acc = sqrtf(ax*ax + ay*ay + az*az);
if ((fabsf(wx) < 1.0f) && (fabsf(wy) < 1.0f) && (fabsf(wz) < 1.0f)
    && (fabsf(acc - 1.0f) < 0.15f))
{
    if (static_cnt < 20U) static_cnt++;     // 连续静止 20 次才算真静止
}
else
{
    static_cnt = 0U;                         // 一动就清零
}

if (static_cnt >= 20U)
{
    gyro_bias[0] += (gx - gyro_bias[0]) * 0.002f;   // 极慢地往真实值靠
    gyro_bias[1] += (gy - gyro_bias[1]) * 0.002f;
    gyro_bias[2] += (gz - gyro_bias[2]) * 0.002f;
    wx = 0.0f;  wy = 0.0f;  wz = 0.0f;              // 静止时直接归零
}
```

两个设计要点：

- **连续 20 次才认静止**。单次判断很容易被抖动骗过去，连续几十毫秒都静止，才算真静止。
- **修正系数 0.002 很小**。这是故意的：宁可修得慢，也不能被一次误判带偏。0.002 相当于几百次静态样本才把零偏拉动一点。

另外还有一行很实用的「死区」：

```c
if (fabsf(wx) < 0.6f) { wx = 0.0f; }   // 小于 0.6°/s 直接当 0
```

不加这个，静止时的小幅噪声会被积分成「缓慢旋转」，车停着停着自己转头。

### 10.7 yaw 角解算与倾斜补偿

这是项目里最有技术含量的一段。先看公式：

![yaw 角速度的倾斜补偿](assets/ch10-03.png)

```
ψ̇ = (wy·sinφ + wz·cosφ) / cosθ
```

- `φ` 是 roll（横滚角），`θ` 是 pitch（俯仰角）；
- `ψ̇` 是地面坐标系下的偏航角速度；
- `wy`、`wz` 是陀螺仪机体坐标系的 y、z 轴角速度。

**为什么需要这个公式？**

陀螺仪装在车上，测的是**机体坐标系**下的角速度。车只要有一点点倾斜（装配不平、地面不平、加减速时车身俯仰），z 轴就不垂直于地面了，测到的 `wz` 里就混进了 roll 和 pitch 转动的分量。

而我们要的 yaw 是**地面坐标系**下「车头转了多少度」。两个坐标系的轴不重合，读数就不能直接用，必须做投影。

`cosθ` 在分母上，意味着 pitch 越大，同样的 `wz` 对应的实际转弯速率越大——转到 90° 时（车头朝天）`cosθ` 趋近 0，公式直接发散。所以实际用的时候要限制 `θ` 的范围，或者倾斜太大时干脆不信陀螺仪。

小车上倾斜通常很小，`cosθ ≈ 1`，很多人就直接用 `wz` 了。但如果车的装配有 5° 的倾角，跑直线时 yaw 会持续偏，一圈下来能差十几度——这就是为什么循迹小车走直线会慢慢歪。

### 10.8 这一章容易错的地方

1. **不标定零偏**，yaw 一直漂。
2. **标定时车在动**，标出来的零偏是错的。
3. **量程选太小**，急转弯时陀螺仪饱和，读数卡在 32767。
4. **六个轴分开读**，时间不同步，姿态错位。
5. **积分不用真实 Δt**，用「以为的循环周期」，误差累积。
6. **忘了换算**，直接把原始值当 °/s 用，数值差几十倍。
7. **I2C 读数偶尔失败没检查**，一个坏数据进了积分，角度直接跳。

---

## 第 11 章 VL53L0X 激光测距

VL53L0X 是 ToF（Time of Flight，飞行时间）激光测距模块：发一束红外激光出去，测反射回来的时间，算出距离。

它的好处是**测距的活全在芯片里干完了**。`c·t/2` 你不用算，芯片内部的 DSP 算好，把毫米数放在寄存器里等你来拿。所以单片机这一侧要做的只有一件事：通过 I2C 把那个数读出来。

这一章的价值在于：它把前面 I2C、OLED 显示、整数拆位几条线全串起来了。

### 11.1 整条数据链

```
芯片内部 DSP 算好距离
   → 16 位大端整数放在 0x1E / 0x1F
   → ST API 发起「写寄存器指针 + 重复起始 + 连读 12 字节」
   → 软件 I2C 用开漏 GPIO 把这帧逐位变成 SCL/SDA 电平
   → 收回的字节按 (高字节 << 8) | 低字节 拼成毫米数
   → 状态判定后交给应用层（OLED 显示）
```

从上到下四层，每一层都能单独出问题：寄存器地址错了、I2C 时序错了、字节拼反了、显示函数参数错了。所以调这个模块，**从最底层往上看**，别一上来就怀疑算法。

### 11.2 取数：ReadContinuous 做了什么

```c
uint16_t Distance_mm;
uint8_t  RangeStatus;

uint8_t Status = VL53L0X_ReadContinuous(&Distance_mm, &RangeStatus);
```

注意传的是 `&Distance_mm`——变量**地址**，不是值。函数内部通过这个指针，把结果写回 main 里的变量。

函数内部依次做四件事：

1. **`VL53L0X_GetMeasurementDataReady()`**：问芯片「这一帧测完了吗」。
   - 没测完 → 立刻返回 `NOT_READY`，main 里的分支都不进，屏幕保持旧值；
   - 测完了 → 继续下一步。
2. **`VL53L0X_GetRangingMeasurementData()`**：通过软件 I2C 读结果结构体。`.RangeMilliMeter` 是毫米数，`.RangeStatus` 是状态码。
3. **`VL53L0X_ClearInterruptMask()`**：清中断。不清的话芯片不再触发下一帧测量，读数就永远停在那一个值。
4. **`*pDistance_mm = 距离值`**：把毫米数写进你传进来的变量。

这里有个容易困惑的点：**函数有两个「输出通道」**。返回值 `Status` 只表示状态（成功 / 没测完 / 出错），距离本身是通过指针参数带出来的。

可以这样理解：`Distance_mm` 是一个盒子，`&Distance_mm` 是把盒子的位置告诉函数，函数往盒子里放新数字。

### 11.3 12 字节的结果寄存器块

芯片每测完一帧，把一批结果写进从 **0x14** 开始的连续寄存器。API 一次连读 12 个字节：

```c
VL53L0X_ReadMulti(Dev, 0x14, localBuffer, 12);
```

| 下标 | 寄存器 | 内容 | 格式 |
| --- | --- | --- | --- |
| buf[0] | 0x14 | 结果状态字（高 4 位是器件错误码） | 8 位 |
| buf[1] | 0x15 | 保留 | — |
| buf[2]、buf[3] | 0x16、0x17 | 有效 SPAD 数量 | 8.8 定点 |
| buf[4]、buf[5] | 0x18、0x19 | 未使用 | — |
| buf[6]、buf[7] | 0x1A、0x1B | 回波信号率（判断信号强弱） | 9.7 定点 |
| buf[8]、buf[9] | 0x1C、0x1D | 环境光率（底噪） | 9.7 定点 |
| buf[10]、buf[11] | 0x1E、0x1F | **最终距离** | 16 位整数，单位 mm |

这么多字节里，我们只用最后两个。那为什么要一次读 12 个？

因为**一次连读比读两次快**，而且状态字、信号率、环境光率是判断「这一帧可不可信」的依据——API 内部要用它们来算 `RangeStatus`。少了这些，你只知道距离，不知道这个距离靠不靠谱。

两个关键事实：

- **大端序（MSB first）**：高字节在低地址，总线上先发。距离 452 mm = 0x01C4，则 0x1E 存 0x01、0x1F 存 0xC4。
- **距离本身就是毫米整数**，不需要任何飞行时间换算。

### 11.4 总线上的一帧长什么样

```
S   0x52(W)  A   0x14  A   Sr   0x53(R)  A   0x01  A   0xC4  A   …其余10字节…  A/N   P
```

| 段 | 含义 | 谁拉 SDA |
| --- | --- | --- |
| S | 起始条件 | 主机 |
| 0x52 W | 7 位地址 0x29 左移 1 位、最低位补 0 | 主机 |
| A | 芯片在第 9 个时钟拉低 SDA 应答 | 芯片 |
| 0x14 | 寄存器指针，告诉芯片从哪开始读 | 主机 |
| Sr | 重复起始，不发 STOP，总线保持占用 | 主机 |
| 0x53 R | 同地址最低位补 1 | 主机 |
| 0x01…0xC4… | 12 字节数据，寄存地址自动递增 | 芯片 |
| A / N | 前 11 个继续应答，最后一个不应答 | 主机 |
| P | 停止条件 | 主机 |

两个必须搞明白的地方：

1. **读之前为什么要先写 0x14？** I2C 协议本身只发设备地址，不带「读哪个寄存器」的概念。所以必须先以「写」的身份把寄存器地址告诉芯片，再用重复起始切成「读」。
2. **0x52/0x53 怎么来的？** `0x29 << 1 = 0x52`（写），`0x52 | 0x01 = 0x53`（读）。工程里的 `VL53L0X_I2C_ADDRESS_8BIT = 0x52` 就是这个。

### 11.5 字节怎么拼成毫米数

```c
tmpuint16 = VL53L0X_MAKEUINT16(localBuffer[11], localBuffer[10]);
```

这个宏的定义是：

```c
#define VL53L0X_MAKEUINT16(lsb, msb)  (uint16_t)((((uint16_t)msb) << 8) + (uint16_t)lsb)
```

注意形参顺序是**先低后高**（lsb, msb），而调用时传的是 `buf[11]`（低字节）在前、`buf[10]`（高字节）在后。这个顺序很容易记反，记反了距离会变成几十米这种离谱值。

代入 buf[10] = 0x01、buf[11] = 0xC4：

```
(0x01 << 8) | 0xC4 = 0x01C4 = 452 mm
```

拼完之后 API 还会做两步加工（一般都关闭，所以读数就是距离）：

- **线性增益修正**（LinearityCorrectiveGain，默认 1000 = 不修正）；
- **串扰修正**（默认关闭）。

状态码则是另一条线：`buf[0]` 结合信号率、环境光率的阈值，翻译成 0~5 的 `RangeStatus`。**0 = Valid（有效）**，其余分别是信号太弱、环境光太强、测距太远之类的。

### 11.6 把数字画到 OLED 上

`OLED_ShowDistance` 只有三行，把屏幕第 2 行切成三段：

```c
OLED_ShowString(2, 1,  "Dist:");              // 第 1~5 列固定文字
OLED_ShowNum   (2, 6,  Distance_mm, 4);       // 第 6~9 列放 4 位数字
OLED_ShowString(2, 10, "mm  ");               // 第 10~13 列单位，末尾两个空格擦残影
```

**整数怎么变成字符？** `OLED_ShowNum` 不认识「数」，只会显示「字符」。它用 `Number / 10^n % 10 + '0'` 把整数逐位拆开。以 452、固定 4 位为例：

| 循环 i | 计算 | 这一位 | 转字符 |
| --- | --- | --- | --- |
| 0 | 452 / 1000 % 10 = 0 | 0 | '0' |
| 1 | 452 / 100 % 10 = 4 | 4 | '4' |
| 2 | 452 / 10 % 10 = 5 | 5 | '5' |
| 3 | 452 / 1 % 10 = 2 | 2 | '2' |

不足 4 位补 0，所以 452 显示成 `0452`。定长显示的好处是**数字跳动时位置不左右晃**——如果用变长显示，距离从 99 变到 100 时整个数字会往左挪一格，看着很难受。

`+ '0'` 是把数字 0~9 转成对应的 ASCII 字符。ASCII 表里字符 '0' 是 0x30，往后依次是 '1'、'2'…… 所以 `4 + '0'` 就是字符 '4'。

**字符怎么变成屏幕上的光点？** 屏幕是 128×64 像素，按「页」管理：8 页 × 128 列，每页 8 个像素高。一个 8×16 的字符正好占两页。

`OLED_ShowChar` 拿字符去字库表 `OLED_F8x16` 查 16 个字节的字模：前 8 字节画上半页，后 8 字节画下半页，每个字节的 8 个 bit 直接对应 8 个像素的亮灭。

然后 `OLED_SetCursor` 先发 I2C 命令把光标移到目标页和列，`OLED_WriteData` 再把字模字节写进驱动芯片 SSD1306 的显存——对应的像素就亮了。

### 11.7 几个容易困惑的地方

- **`while(1)` 一秒刷三十次，为什么不闪？** 因为新数据直接覆盖写同一位置的显存，不整屏擦除。人眼看到的是数字平滑变化。
- **`"mm "` 后面为什么加两个空格？** 用空白把上一帧可能残留的字符盖掉，避免拖影。距离从 452 变成 45 时，不擦的话屏幕上会留着「2」。
- **`else if (Status != VL53L0X_NOT_READY)` 是什么意思？** 「既不是成功、也不是没测完」——那才是真的出错了，才在第 4 行报错并重启测量。
- **为什么要清中断？** 不清中断掩码，芯片认为你还没取走上一次结果，不会再测下一帧。现象是读数「卡住不动」。

> 坑：VL53L0X 对黑色、绒毛、倾斜面的反射很弱，测出来会偏大甚至报信号失败。测距值突然跳到 2 米，先看看前面有没有穿黑衣服的人走过，再怀疑代码。

### 11.8 这一章容易错的地方

1. **`MAKEUINT16` 参数顺序搞反**，距离变成几万毫米。
2. **读之前没写寄存器指针**，读回来全是 0xFF。
3. **最后一个字节回了 ACK**，从机继续吐数据，后面的帧全乱。
4. **没清中断**，读数卡在第一次的值。
5. **不判断 RangeStatus**，信号失败时把错误值当真距离用，车直接撞墙。
6. **把 `&Distance_mm` 写成 `Distance_mm`**，编译报错或者传进去一个随机地址。

---

## 第 12 章 PID 闭环控制

PID 是小车项目的核心。没有它，电机只能「给多少电压转多快」，路面一变、电池一掉，速度就飘。有了它，速度才是一个能被「设定」的量。

这一章分两块：前三节是原理，后面是工程上真正好用的写法（前馈 + 死区 + 限幅）。**原理不难，难在调参和工程细节。**

### 12.1 开环与闭环

**开环**：控制器不知道被控对象的实际状态，发完指令就不管了。

```
目标值 → 控制器 → 被控对象 → 输出
```

给电机 50% 占空比，它转不转、转多快，控制器完全不知道。

**闭环**：被控对象把实际值反馈回来，控制器根据**误差**修改输出。

![开环与闭环](assets/ch12-01.png)

区别就在多了那条从输出回到输入的线。有了这条线，系统才能「看见自己」，从而自己纠正。

PID 的目标很明确：**让误差始终趋近于 0**，也就是让实际值一直贴着设定值。

在小车上，反馈源是编码器测出的转速，控制量是 PWM 占空比：

```
设定速度 → PID → PWM 占空比 → 电机 → 实际转速 → 编码器 → 回到 PID
```

### 12.2 PID 公式

![PID 公式与系统框图](assets/ch12-02.png)

```
误差：error(t) = target(t) - actual(t)

      ┌──── P ────┐  ┌───── I ─────┐  ┌────── D ──────┐
out = Kp · error + Ki · ∫error dt  + Kd · d(error)/dt
```

误差分成三路并行处理，三路结果相加，就是输出。`Kp`、`Ki`、`Kd` 是每一路的**权重**。

看框图更直观：目标值减实际值得到误差，误差同时送进三个方框——比例方框直接乘 Kp，积分方框累积后乘 Ki，微分方框求导后乘 Kd，三路在右边相加，输出给被控对象。

### 12.3 三项分别在干什么

**P（比例项）**

输出只跟**当前误差**有关，和历史无关。误差大就出力大，误差小就出力小。

- Kp 越大，响应越快，但容易振荡；
- **纯 P 控制一定有稳态误差**。

为什么一定有？想象小车要维持一个速度，必须持续克服摩擦力和风阻。摩擦力存在，就必须有一个持续的推力。而纯 P 控制的输出 = Kp × 误差，要输出不为 0，误差就不能为 0。

所以系统最终会停在「出力刚好等于阻力」的那个状态，此时实际速度比目标速度**永远差一点**。差多少取决于 Kp：Kp 越大差得越少，但永远消不掉。

**I（积分项）**

把历史上所有时刻的误差**累加**起来，乘 Ki 输出。

它的作用就是消掉那个稳态误差：只要还有误差，积分就继续涨，输出继续加大，直到误差变成 0 为止。误差为 0 时，P 项输出 0，但积分项保留着累加值，继续提供那个「克服摩擦力的推力」——这就是系统稳定运行的状态。

- Ki 越大，稳态误差消失得越快；
- 但 Ki 太大，会**超调**，而且带来滞后。

滞后的典型表现：车已经在全速跑了，突然下命令减速，但积分项里还积着一大堆正的误差，它会**阻碍减速**，车冲过头才开始降。这就是积分饱和（integral windup），工程上要加积分限幅。

**D（微分项）**

输出取决于误差变化的**斜率**，也就是趋势。

- 误差急剧变大时，D 项输出反方向的作用力，**阻碍误差突变**；
- 相当于给系统加阻尼，**抑制超调**；
- 有「预测未来」的味道：斜率大说明马上要冲过头了，提前刹车。

Kd 越大阻尼越强，但系统会变「迟钝」，而且**对噪声极其敏感**——编码器读数的抖动会被微分放大成剧烈的输出抖动。所以实际工程里 D 项常常不用，或者加了很强的低通滤波才用。

### 12.4 离散形式：单片机里真正跑的公式

单片机是离散采样的，每隔固定周期 T 采一次，所以积分变成求和、微分变成差分：

![离散形式的 PID](assets/ch12-03.png)

```
out(k) = Kp·error(k) + Ki·T·Σerror(j) + Kd·(error(k) - error(k-1))/T
```

- `error(k)`：第 k 次采样的误差；
- `Σerror(j)`：从第 0 次到第 k 次的误差累加；
- `(error(k) - error(k-1))/T`：相邻两次误差之差，近似斜率。

几何意义很好理解：

![积分是面积，微分是斜率](assets/ch12-04.png)

- **积分 ≈ 误差曲线下的面积**，用一个个小矩形去逼近，矩形宽 T、高 error(j)，所以面积 = T·Σerror(j)；
- **微分 ≈ 曲线在该点的切线斜率**，用相邻两点的差商近似。

因为采样周期 T 是固定的，可以把它直接并进 Ki、Kd 里（相当于换了一套单位），公式简化成：

```
out(k) = Kp·error(k) + Ki·Σerror(j) + Kd·(error(k) - error(k-1))
```

这就是代码里真正写的那一行。注意此时 Ki、Kd 的量纲已经和连续公式不同了，但它们本来就是要靠试出来的，无所谓。

### 12.5 位置式与增量式

**位置式**：直接算出输出的绝对值（比如 PWM 占空比应该是 800）。

- 积分项累加全部历史误差；
- 输出就是最终值，直接给执行器；
- 缺点：如果中途出错（比如积分被噪声带偏），要很久才能纠正回来。

**增量式**：算出的是「这次比上次变化多少」`Δout`。

```
Δout(k) = Kp·(e(k)-e(k-1)) + Ki·e(k) + Kd·(e(k)-2e(k-1)+e(k-2))
out(k) = out(k-1) + Δout(k)
```

- 只需要保存最近两次误差，内存小；
- 天然有「保持上次输出」的能力，适合手动/自动切换（切过来时不会突跳）；
- 缺点：依赖上一次的输出值。如果上次输出因为干扰错了，误差会一直传下去。

小车调速一般用位置式，因为输出就是 PWM，含义清楚，配上积分限幅就够了。

### 12.6 参数怎么调

顺序是固定的：**先 P，再 I，最后（可选）D**。

1. **调 Kp**：从 0 开始慢慢加，加到电机能较快接近目标速度、且不振荡。此时速度会比目标值低一点，正常。
2. **加 Ki**：从很小的值开始，加到稳态误差基本消失。加太多会看到速度冲过头再回落，来回几次才稳。
3. **加 Kd**（一般不用）：如果超调明显、系统反应太「猛」，可以加一点抑制。加多了会抖。

调参时的观察方法：

- 把目标速度、实际速度一起打到串口，画成两条曲线看，比盯着电机直观得多；
- 用阶跃响应（从 0 突然给一个目标速度）看上升时间、超调量、稳定时间；
- 一次只改一个参数，改完记录，别同时动三个。

### 12.7 工程上的三个改进

纯 PID 在真实小车上往往不够好，原因很实在：电机有死区、响应有延迟、电池电压会掉。所以工程代码一般是这样的：

```c
float PID_Calc(PID *p, float err)
{
    /* --- P --- */
    float p_term = p->Kp * err;

    /* --- I：累加 + 限幅 --- */
    p->integral += err;
    if (p->integral > p->i_max) p->integral = p->i_max;
    if (p->integral < p->i_min) p->integral = p->i_min;
    float i_term = p->Ki * p->integral;

    /* --- D：差分 --- */
    float d_term = p->Kd * (err - p->prev_err);
    p->prev_err = err;

    /* --- 求和 + 输出限幅 --- */
    float out = p_term + i_term + d_term;
    if (out > p->out_max) out = p->out_max;
    if (out < p->out_min) out = p->out_min;

    return out;
}
```

**① 积分限幅**

`integral` 一定要限幅。否则目标速度突然变化时，误差持续为正，积分一路涨到几万，等速度追上来了，积分还很大，输出继续推——车冲过头，然后反过来积负值，来回振荡。

限幅的值按输出量程的 30%~50% 估就行。

**② 输出限幅**

PWM 占空比只有 -1000~1000（或 0~1000），PID 算出来的值可能远超这个范围。不限幅的话，`TIM_SetCompare` 收到一个 5000 会直接溢出成奇怪的占空比。

**③ 前馈 + 死区补偿**

这是让小车调速「好用」的关键一步：

```c
float Speed_PI(PID *p, int16_t target, float meas)
{
    float err = target - meas;

    /* 前馈 + 死区补偿 */
    float ff = (target >= 0.0f) ? (FF_GAIN * target + FF_DZ)
                                : (FF_GAIN * target - FF_DZ);

    /* PID 只负责修正误差 */
    float pid = PID_Calc(p, err);

    float out = ff + pid;
    if (out >  1000.0f) out =  1000.0f;
    if (out < -1000.0f) out = -1000.0f;
    return out;
}
```

**前馈（FF_GAIN × target）**：开环情况下，目标速度大致对应一个 PWM 值，先直接把这部分给它。PID 只需要修正「还差的那一点」，响应比纯 PID 快得多。

道理很简单：纯 PID 一开始输出是 0，全靠误差一点点把输出顶上去，慢；前馈直接把输出送到「差不多对」的位置，PID 从小误差开始修，快。

**死区补偿（±FF_DZ）**：PWM 占空比太小时电机根本不转（克服不了静摩擦和驱动芯片的死区）。所以正转时多给 25 个计数，反转时少给 25 个——保证小目标速度下电机也能启动。

不加这个补偿，会出现「给 5% 占空比电机不动，给 6% 突然猛转」的跳变，低速根本调不稳。

### 12.8 这一章容易错的地方

1. **积分不限幅**，速度大幅变化时来回振荡。
2. **输出不限幅**，PWM 值溢出，电机行为失常。
3. **误差方向搞反**（`actual - target`），PID 变成正反馈，电机直接飞车。
4. **采样周期不稳定**，PID 参数按 10 ms 调的，实际有时 20 ms，效果差一半。
5. **D 项被噪声支配**，编码器抖动被放大，输出乱跳。
6. **只用纯 P**，永远差一点速度，还以为是电机不行。
7. **调参同时改三个**，改完不知道是哪个起的作用。

---

## 第 13 章 中断与 NVIC

前面几章一直在用中断，但没系统讲过。这一章把「谁能打断谁」「优先级怎么排」这两件事说清楚。

中断的价值在于**不占 CPU**。轮询按键要一直问「按了吗按了吗」，中断则是「按了叫我」。后者让 CPU 有时间干正事。

### 13.1 中断是怎么发生的

以串口收到一个字节为例：

1. 外设内部状态变化（RDR 里有了新数据），置起标志位；
2. 如果这个外设的「中断使能位」也开着，外设向 NVIC 发出中断请求；
3. NVIC 检查这个中断的优先级，决定是立刻响应，还是等当前中断执行完；
4. 响应时，CPU 保存现场（把当前执行位置、寄存器压栈），跳到**中断服务函数**；
5. 函数执行完，恢复现场，回到被打断的地方继续跑。

整个过程对主程序是透明的，主程序只感觉「卡了一下」。

### 13.2 NVIC：中断的调度员

NVIC（Nested Vectored Interrupt Controller，嵌套向量中断控制器）是 Cortex-M 内核的一部分，负责管理所有中断。

F103 有 60 个可屏蔽中断通道，每个通道都有一个 4 位宽的优先级寄存器，可以填 0~15（**数字越小优先级越高**）。

但这 4 位不是全用来排「谁先谁后」的，而是被切成两段：

| 分组 | 抢占优先级位数 | 子优先级位数 | 抢占级数 | 子优先级级数 |
| --- | --- | --- | --- | --- |
| 分组 0 | 0 | 4 | 1 | 16 |
| 分组 1 | 1 | 3 | 2 | 8 |
| 分组 2 | 2 | 2 | 4 | 4 |
| 分组 3 | 3 | 1 | 8 | 2 |
| 分组 4 | 4 | 0 | 16 | 1 |

- **抢占优先级**：决定能不能打断正在执行的中断（中断嵌套）。
- **子优先级**：只有在抢占优先级相同时才起作用，决定同时挂起时谁先执行，**不能打断**。

绝大多数工程用**分组 2**（2 位抢占 + 2 位子优先级），也就是抢占 0~3、子优先级 0~3，够用且好理解。

![抢占优先级与子优先级](assets/ch13-01.png)

规则一句话：**抢占优先级高的可以打断抢占优先级低的；相同抢占优先级之间不能互相打断，只能排队（按子优先级，再按通道号）。**

举个例子，假设分组 2：

| 中断 | 抢占 | 子 |
| --- | --- | --- |
| 串口 | 1 | 0 |
| 定时器 | 2 | 0 |
| 编码器 | 0 | 3 |

执行顺序：编码器（抢占 0）可以打断串口和定时器；串口（抢占 1）可以打断定时器；反过来都不行。

> 坑：配置 NVIC 优先级之前一定要先设分组。如果代码里同时有 `NVIC_PriorityGroupConfig(NVIC_PriorityGroup_2)` 和某个库函数默认设的分组 0 在打架，优先级的表现会完全不符合预期。整个工程只设一次分组，放在 `main()` 开头。

### 13.3 外部中断 EXTI

GPIO 触发的中断走 EXTI（外部中断/事件控制器）。它把 16 个引脚线（PX0~PX15）映射到中断线上。

要配三样：AFIO 的引脚映射、EXTI 的触发方式、NVIC 的优先级。

```c
// PB0 下降沿触发
RCC_APB2PeriphClockCmd(RCC_APB2Periph_AFIO, ENABLE);
GPIO_EXTILineConfig(GPIO_PortSourceGPIOB, GPIO_PinSource0);

EXTI_InitTypeDef EXTI_InitStructure;
EXTI_InitStructure.EXTI_Line    = EXTI_Line0;
EXTI_InitStructure.EXTI_Mode    = EXTI_Mode_Interrupt;      // 中断（不是事件）
EXTI_InitStructure.EXTI_Trigger = EXTI_Trigger_Falling;     // 下降沿
EXTI_InitStructure.EXTI_LineCmd = ENABLE;
EXTI_Init(&EXTI_InitStructure);

NVIC_InitTypeDef NVIC_InitStructure;
NVIC_InitStructure.NVIC_IRQChannel                   = EXTI0_IRQn;
NVIC_InitStructure.NVIC_IRQChannelPreemptionPriority = 1;
NVIC_InitStructure.NVIC_IRQChannelSubPriority        = 0;
NVIC_InitStructure.NVIC_IRQChannelCmd                = ENABLE;
NVIC_Init(&NVIC_InitStructure);
```

中断函数里必须清标志：

```c
void EXTI0_IRQHandler(void)
{
    if (EXTI_GetITStatus(EXTI_Line0) == SET)
    {
        // 处理
        EXTI_ClearITPendingBit(EXTI_Line0);   // 不清会反复进中断
    }
}
```

注意 EXTI 的一个限制：**同一个编号的引脚共用一条中断线**。PA0、PB0、PC0 都连到 EXTI0，同一时刻只能有一个作为中断源。如果项目里 PB0 和 PA0 都要做外部中断，就会冲突，得换引脚。

### 13.4 中断里能做什么，不能做什么

中断服务函数应该**尽量短**。它执行的时候，同优先级和低优先级的中断都得等着，主程序也停着。

**可以做**：读寄存器、置标志位、把数据丢进缓冲区、清中断标志。

**不要做**：

| 不要做 | 原因 |
| --- | --- |
| `HAL_Delay()` / `Delay_ms()` | 靠 SysTick 计数，而同优先级下 SysTick 进不来，直接死等 |
| `printf` 长字符串 | 阻塞几十毫秒，其他中断全被推迟 |
| 浮点运算、`sqrt` | 慢，而且可能触发 FPU 上下文问题 |
| 大量内存拷贝 | 同上 |
| 调用同一个中断里用的非重入函数 | 数据被改乱 |

正确姿势：中断里只做「标记 + 存数据」，处理放到主循环：

```c
volatile uint8_t uart_flag = 0;      // 注意 volatile
uint8_t uart_buf[64];

void USART1_IRQHandler(void)
{
    if (USART_GetITStatus(USART1, USART_IT_RXNE) == SET)
    {
        uart_buf[idx++] = USART_ReceiveData(USART1);
        uart_flag = 1;               // 只打个标记
    }
}

// 主循环里
if (uart_flag)
{
    uart_flag = 0;
    ProcessPacket(uart_buf);         // 耗时的活放这里
}
```

`uart_flag` 前面的 `volatile` 不能省，原因在第 14 章讲——不加的话编译器会认为这个变量在循环里不会变，把读取优化掉，主循环就永远看不到标记。

### 13.5 HAL 里的中断写法

HAL 把中断处理分成了两层：

- `stm32f1xx_it.c` 里的 `xxx_IRQHandler()`：HAL 生成的，只调 `HAL_xxx_IRQHandler()`；
- `HAL_xxx_IRQHandler()`：HAL 内部判断标志、清标志，然后调用**回调函数**。

所以业务代码不需要改 `it.c`（改了重新生成 CubeMX 会覆盖），只需要重写回调：

```c
void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim)
{
    if (htim == &htim3) { /* 定时器 3 的周期到了 */ }
}

void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
{
    if (GPIO_Pin == GPIO_PIN_0) { /* PA0 的边沿来了 */ }
}

void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart)
{
    if (huart == &huart1) { /* 收到一个字节 */ }
}
```

这样做的好处是：CubeMX 重新生成代码时，你在 USER CODE 区之外写的东西会被清掉，而回调函数写在 USER CODE 区里就安全。

### 13.6 这一章容易错的地方

1. **没设优先级分组**，或者设了两次互相打架。
2. **中断函数名写错**（少个字母、大小写不对），编译通过但不进中断。
3. **忘了清中断标志**，程序反复进中断，看着像死机。
4. **中断里调 `HAL_Delay`**，卡死。
5. **两个引脚共用 EXTI 线**，只有一个能用。
6. **共享变量没加 `volatile`**，主循环看不到变化。
7. **中断优先级设得过高**（比如 0）给了一个很频繁的中断，其他中断全被饿死。

---

## 第 14 章 FLASH 与 volatile

这一章讲两件看似无关、实际经常一起出现的事：**怎么把参数存下来**（FLASH 读写），以及**为什么编译器会把你写对的代码优化坏**（volatile）。

小车项目里两者都会用到：存一个「里程校准系数」要写 FLASH，读编码器计数要加 volatile。

### 14.1 存储器地图

F103 的地址空间是统一编址的，不同区域对应不同的物理存储器：

| 区域 | 起始地址 | 内容 |
| --- | --- | --- |
| FLASH | 0x0800 0000 | 程序代码、const 常量 |
| SRAM | 0x2000 0000 | 全局变量、栈、堆 |
| 外设寄存器 | 0x4000 0000 起 | GPIO、定时器、串口…… |
| 内核外设 | 0xE000 0000 起 | NVIC、SysTick、DWT |

所以「访问一个地址」和「访问一个变量」在硬件层面是一样的——都是往某个地址读或写。这就是为什么可以用指针直接操作寄存器：

```c
// 读 0x08000000 处的半字
uint16_t data = *(volatile uint16_t *)0x08000000;

// 往 0x08000000 写 0x1234
*(volatile uint16_t *)0x08000000 = 0x1234;
```

标准库里的 `GPIOA->ODR`、`TIM2->CNT` 这些写法，本质就是这种指针访问的封装，只是把地址换成了结构体成员的偏移。

![用指针读写指定地址的存储器](assets/ch14-01.png)

图里的两个式子拆开念一遍就懂了：`*(uint16_t *)0x08000000` 是「把 0x08000000 当成一个 16 位变量的地址，取它的值」；前面加 `(volatile)` 是告诉编译器「别优化，每次都真读」。而 `__IO` 这个宏就是 `volatile` 的别名，所以 `*(__IO uint16_t *)0x08000000` 读起来拗口，意思其实一样。

> 提示：`__IO` 这个宏就是 `volatile`。看到 `*(__IO uint32_t *)0x40020014` 这样的写法，拆开看就是「把这个地址当 volatile 的 32 位无符号整数来读写」。

### 14.2 volatile：告诉编译器「这个值会自己变」

先看一个真实会踩的坑：

```c
uint8_t flag = 0;

void EXTI0_IRQHandler(void)
{
    flag = 1;          // 中断里改
}

int main(void)
{
    while (1)
    {
        if (flag == 1)  // 主循环里读
        {
            flag = 0;
            DoSomething();
        }
    }
}
```

这段代码在 `-O2` 优化下**不工作**。原因：编译器分析 `main()` 发现循环里没有任何代码修改 `flag`，于是把 `flag == 1` 的读取提到循环外面，只读一次。中断里改了内存，但主循环用的是寄存器里的旧副本，永远看不到变化。

加上 `volatile` 就好了：

```c
volatile uint8_t flag = 0;
```

`volatile` 的含义是：**这个变量是易变的，每次访问都必须真的去内存读写，不许缓存到寄存器，也不许优化掉。**

三种必须加 `volatile` 的场景：

**① 外设寄存器**

寄存器的值会被硬件改动，不是只有 CPU 能写。所以寄存器定义必须加：

```c
#define GPIOB_IDR   (*(volatile uint32_t *)0x40020410)
```

不加的话，你连续读两次 IDR，编译器可能只读一次、复用旧值，读不到引脚的实时电平。

**② 中断和主循环共享的变量**

就是上面那个 `flag`。

**③ 多任务/多流程共享的标志**

比如 DMA 传输完成标志、串口接收计数。

反过来说，**普通局部变量不要加 volatile**。加了会让编译器放弃优化，代码变慢，没有任何好处。

### 14.3 FLASH 的物理特性

这几个特性决定了 FLASH 的用法：

1. **写入只能 1 → 0**，不能 0 → 1。
2. **擦除是把整片变回 1**（0xFF）。
3. **擦除的最小单位是页**（F103 小容量是 1 KB，中容量 1 KB，大容量 2 KB）。
4. **写之前必须先擦**，否则写进去的是「原值和 0 相与」的结果。
5. **擦写次数有限**（约 1 万次），别在循环里频繁写。

所以「保存一个参数」的实际流程是：擦整页 → 把这一页所有数据重新写一遍。这就带来一个设计问题：如果你把参数直接存在某一页，每次改一个字节都要擦掉整页，其他参数也得跟着重写。

常见解法是「整页只存一组参数」，页里的 1 KB 分成 512 个半字，第一个半字当标志，后面 511 个存参数。这样一次擦写就能保存全部。

### 14.4 掉电保存的典型写法

```c
#define STORE_ADDR   0x0800FC00     // 最后一页
#define STORE_MAGIC  0xA5A5

void Store_Init(void)
{
    // 先读第一个半字，看看这页初始化过没有
    if (MyFLASH_ReadHalfWord(STORE_ADDR) != STORE_MAGIC)
    {
        MyFLASH_ErasePage(STORE_ADDR);                       // 擦整页
        MyFLASH_ProgramHalfWord(STORE_ADDR, STORE_MAGIC);    // 写标志

        for (uint16_t i = 1; i < 512; i++)                   // 其余清零
        {
            MyFLASH_ProgramHalfWord(STORE_ADDR + i * 2, 0x0000);
        }
    }
}
```

逻辑很清楚：

- 上电先读标志位；
- **不等于 0xA5A5** → 说明这页没初始化过（新芯片是 0xFF）或者数据坏了 → 擦除、写标志、全部清零；
- **等于 0xA5A5** → 认为是正常数据，直接跳过，保留上次存的参数。

为什么需要一个「魔数」？因为新芯片擦除后全是 0xFF，你没法区分「没存过」和「存过但值就是 0xFF」。用 0xA5A5 这种几乎不可能自然出现的值当标记，就能可靠判断。

再看容量：

```
一个半字 = 2 字节
512 个半字 = 1024 字节 = 1 KB = F103 的一页
```

`0x0800FC00` 是 64 KB FLASH 的最后一页起始地址（0x08000000 + 0xFC00）。用它存参数，正好一整页。

### 14.5 别让程序占了你存参数的页

默认情况下，Keil 编译出来的程序会从 0x08000000 开始往后放，具体占多少看你代码大小。如果代码刚好长到 0x0800FC00，就会被写进你存参数的那一页——一烧程序，参数全没了，甚至程序自己跑飞。

解决办法是把 IROM1 的 Size 改小，给参数区留出空间：

![在 Keil 里缩小 IROM1 的 Size](assets/ch14-02.png)

图中 IROM1 是 `Start 0x8000000, Size 0x10000`（64 KB，整片）。如果你要留最后一页（1 KB）存参数，就改成 `Size 0xFC00`（64512 字节）。

改小之后，链接器就不会把代码放到最后那一页，编译器发现超了会直接报错——这比悄悄覆盖好得多。

> 坑：改完 IROM1 的 Size 一定要重新编译并确认没有报错。有些工程改了 Size 但没重新 build，烧进去的还是旧程序，看起来「参数还是被覆盖了」。

### 14.6 读写函数的实现要点

标准库没有现成的 FLASH 读写函数（HAL 有 `HAL_FLASH_Program`），自己写的话流程是固定的：

```c
// 半字编程
void MyFLASH_ProgramHalfWord(uint32_t Address, uint16_t Data)
{
    FLASH_Unlock();                                        // 1. 解锁
    FLASH_ProgramHalfWord(Address, Data);                  // 2. 写
    FLASH_Lock();                                          // 3. 上锁
}

// 擦除一页
void MyFLASH_ErasePage(uint32_t Address)
{
    FLASH_Unlock();
    FLASH_ErasePage(Address);
    FLASH_Lock();
}

// 读（不需要解锁，直接按地址读）
uint16_t MyFLASH_ReadHalfWord(uint32_t Address)
{
    return *(volatile uint16_t *)Address;
}
```

三个要点：

- **写和擦都要先解锁**（`FLASH_Unlock`），否则操作被忽略。
- **读不需要解锁**，FLASH 本来就是可读的。
- 真正的工程要检查 `FLASH_GetStatus()`，确认没有写保护错误、编程错误。只是初学者例程常常省掉。

擦一页在 F103 上大约 20~40 ms，写一个半字几微秒。所以**不要在中断里写 FLASH**，几十毫秒的阻塞会让其他中断全部延迟。

### 14.7 这一章容易错的地方

1. **共享标志没加 `volatile`**，优化后主循环看不到变化。
2. **普通变量乱加 `volatile`**，白白损失性能。
3. **写 FLASH 前没擦除**，写进去的值不对。
4. **擦除粒度搞错**（以为能擦一个字节）。
5. **代码区覆盖了参数区**，IROM1 的 Size 没改小。
6. **在中断或高频循环里写 FLASH**，阻塞几十毫秒，还可能把 FLASH 写坏。
7. **没有魔数标记**，分不清「没存过」和「存的是 0」。

---

## 第 15 章 RTC 与 Unix 时间戳

做数据记录、定时开关、闹钟，都需要一个「一直走、断电也不停」的时钟。STM32 用 RTC（实时时钟）做这件事，配套的还有 BKP（备份寄存器）用来存少量关键数据。

这一章顺便把 Unix 时间戳讲清楚——它让「时间」变成一个 32 位整数，处理起来简单得多。

### 15.1 Unix 时间戳：把时间变成一个数

Unix 时间戳的定义：**从 1970 年 1 月 1 日 00:00:00（UTC）到现在，经过了多少秒**。

比如 2026-12-02 13:09:43 这个时刻，时间戳大约是 1796101783。

好处很实在：

- **存一个 32 位整数就够了**，比存「年、月、日、时、分、秒」六个变量省事；
- **比较大小就是比较时间先后**，求时间差直接相减；
- **加减运算就是加减秒数**，算「3 天后」直接 `+3*86400`。

32 位有符号整数能表示到 2038 年 1 月 19 日，这就是著名的「2038 问题」。做产品要考虑这个，用无符号 32 位能撑到 2106 年。

### 15.2 时间戳和年月日怎么互转

**年月日 → 时间戳**：按「年 × 365 + 闰年数 + 月累计天数 + 日」累加，再乘 86400 加上时分秒。

```c
const uint16_t mon_days[12] = {31,28,31,30,31,30,31,31,30,31,30,31};

uint32_t DateToStamp(uint16_t year, uint8_t month, uint8_t day,
                     uint8_t hour, uint8_t min, uint8_t sec)
{
    uint32_t days = 0;

    // 整年：每年 365 天，加上闰年多出来的一天
    for (uint16_t y = 1970; y < year; y++)
    {
        days += 365;
        if ((y % 4 == 0 && y % 100 != 0) || (y % 400 == 0)) days++;
    }

    // 整月
    for (uint8_t m = 1; m < month; m++)
    {
        days += mon_days[m - 1];
        if (m == 2 && ((year % 4 == 0 && year % 100 != 0) || year % 400 == 0))
        {
            days++;   // 闰年二月多一天
        }
    }

    days += day - 1;     // 当月已经过去的天数

    return days * 86400UL + hour * 3600UL + min * 60UL + sec;
}
```

闰年规则别记错：**能被 4 整除，但不能被 100 整除；或者能被 400 整除**。2000 年是闰年，1900 年不是。

**时间戳 → 年月日**：反过来，先算出总天数，再一年一年减、一月一月减。

```c
void StampToDate(uint32_t stamp, uint16_t *year, uint8_t *month, uint8_t *day,
                 uint8_t *hour, uint8_t *min, uint8_t *sec)
{
    uint32_t days = stamp / 86400;
    uint32_t rest = stamp % 86400;

    *hour = rest / 3600;
    *min  = rest % 3600 / 60;
    *sec  = rest % 60;

    *year = 1970;
    while (1)
    {
        uint16_t ydays = ((*year % 4 == 0 && *year % 100 != 0) || *year % 400 == 0) ? 366 : 365;
        if (days < ydays) break;
        days -= ydays;
        (*year)++;
    }

    *month = 1;
    while (1)
    {
        uint8_t mdays = mon_days[*month - 1];
        if (*month == 2 && ((*year % 4 == 0 && *year % 100 != 0) || *year % 400 == 0))
        {
            mdays = 29;
        }
        if (days < mdays) break;
        days -= mdays;
        (*month)++;
    }

    *day = days + 1;
}
```

这段代码在每次刷新显示时都会跑，循环最多几百次，开销可以忽略。

> 提示：算出来的是 **UTC 时间**，要显示北京时间得加 8 小时（28800 秒）。别忘了这一步，不然记录的时间会差 8 小时。

### 15.3 备份域：VDD 断了也能走

STM32 内部划了一块**备份域**，它有两个电源：主电源 VDD 和备用电源 VBAT（通常是纽扣电池）。VDD 掉电时，备份域自动切到 VBAT 供电。

备份域里住着三个东西：

| 外设 | 作用 |
| --- | --- |
| **RTC** | 实时时钟，计数、日历、闹钟、唤醒 |
| **BKP** | 备份寄存器，一组掉电保持的小寄存器 |
| **LSE** | 32.768 kHz 低速外部晶振，给 RTC 提供时钟 |

**BKP 特别有用**：它能在断电、复位、待机唤醒后仍然保留数据。典型用法是存一个标志位，判断「RTC 是不是第一次上电初始化」——不然每次上电都把时间重置成 00:00:00，时钟就没意义了。

BKP 容量很小：中/小容量芯片 20 字节（10 个 16 位寄存器），大容量和互联型 84 字节。存几个标志位、校准值足够。

**LSE 为什么是 32.768 kHz？** 因为 32768 = 2¹⁵，用 15 级二进制分频就能精确得到 1 Hz，硬件实现最简单。

### 15.4 关键一步：解锁备份域

这里有个几乎人人踩一次的坑。

复位之后，**备份域默认是上锁的**，不能写 RTC，也不能写 BKP。要解锁必须：

1. 开 PWR 时钟（PWR 是电源管理外设，`PWR_CR` 里的 DBP 位管着备份域写保护）；
2. 把 `PWR_CR` 的 **DBP 位置 1**；
3. 之后才能配置 RTC 和写 BKP。

```c
RCC_APB1PeriphClockCmd(RCC_APB1Periph_PWR, ENABLE);   // 1. 开 PWR 时钟
RCC_APB1PeriphClockCmd(RCC_APB1Periph_BKP, ENABLE);   //    开 BKP 时钟

PWR_BackupAccessCmd(ENABLE);                          // 2. DBP = 1，解锁备份域

// 3. 现在才能写 BKP / RTC
```

现象是：不写这一句，`BKP_WriteBackupRegister()` 调用成功、不报错，读回来还是旧值。查半天以为芯片坏了。

**PWR 不属于备份域**，它是主电源域的电源管理模块，管电压监测、低功耗模式，以及这个 DBP 解锁位。这也是为什么「低功耗」和「RTC」两件事常常一起出现——都要动 PWR。

### 15.5 RTC 的配置流程

F103 的 RTC 本质是一个 **32 位秒计数器**，配一个 20 位的预分频器：

```
LSE 32.768 kHz → 预分频 32767 → 1 Hz → 每秒计数器 +1
```

`32767` 是 `32768 - 1`，因为预分频是「加 1 后分频」。

配置顺序（F1 的 RTC 有个特殊要求：**必须先进入配置模式**）：

```c
void RTC_Init(void)
{
    // 1. 开时钟、解锁备份域
    RCC_APB1PeriphClockCmd(RCC_APB1Periph_PWR | RCC_APB1Periph_BKP, ENABLE);
    PWR_BackupAccessCmd(ENABLE);

    // 2. 判断是不是第一次配置（用 BKP 存标志）
    if (BKP_ReadBackupRegister(BKP_DR1) != 0xA5A5)
    {
        // 3. 开 LSE
        RCC_LSEConfig(RCC_LSE_ON);
        while (RCC_GetFlagStatus(RCC_FLAG_LSERDY) == RESET);

        // 4. 选 LSE 作为 RTC 时钟
        RCC_RTCCLKConfig(RCC_RTCCLKSource_LSE);
        RCC_RTCCLKCmd(ENABLE);

        // 5. 等同步
        RTC_WaitForSynchro();
        RTC_WaitForLastTask();

        // 6. 设预分频：32768 分频得到 1Hz
        RTC_SetPrescaler(32767);
        RTC_WaitForLastTask();

        // 7. 写入初始时间（比如 2026-12-02 13:00:00）
        RTC_SetCounter(DateToStamp(2026, 12, 2, 13, 0, 0));
        RTC_WaitForLastTask();

        // 8. 写标志，表示已经初始化过
        BKP_WriteBackupRegister(BKP_DR1, 0xA5A5);
    }
    else
    {
        // 不是第一次，直接等同步就能读时间
        RTC_WaitForSynchro();
    }
}
```

读时间就一句：

```c
uint32_t stamp = RTC_GetCounter();      // 秒数
StampToDate(stamp + 8 * 3600, ...);      // 加 8 小时换成北京时间
```

`RTC_WaitForLastTask()` 每次写完寄存器都要调一次。RTC 的寄存器在备份域，写入要同步到低速时钟域，不等的话下一次写可能被丢弃。

### 15.6 唤醒与闹钟

RTC 除了走时，还能当「低功耗的定时器」：

- **闹钟（Alarm）**：设定一个时间点，到点产生中断，把芯片从停止/待机模式叫醒；
- **唤醒定时器（WakeUp）**：设一个周期，每隔一段时间唤醒一次。

待机模式下，普通定时器都停了，只有 RTC 还在跑（它靠 VBAT 供电）。所以「每 10 分钟醒来采一次数据」这种低功耗应用，全靠 RTC 唤醒。

第 16 章会用到这个组合。

### 15.7 这一章容易错的地方

1. **忘了 `PWR_BackupAccessCmd(ENABLE)`**，BKP 和 RTC 写不进去。
2. **不判断「是否首次初始化」**，每次上电时间归零。
3. **闰年判断写错**（只判 `%4`），跨 2100 年就错一天。
4. **没加 8 小时时区偏移**，显示的时间比实际早 8 小时。
5. **LSE 起振失败没检查**，RTC 不走，时间一直是 0。LSE 晶振对负载电容敏感，走线要短。
6. **写 RTC 寄存器后没 `RTC_WaitForLastTask()`**，配置丢失。
7. **用 LSI 当 RTC 时钟**，精度差得离谱（LSI 误差可达几个百分点，一天能差几十分钟）。

---

## 第 16 章 PWR 电源控制

电池供电的设备，续航就是生命。STM32 提供了三种低功耗模式，可以让芯片在没事干的时候「眯一会儿」。

这一章还有个副产品：第 15 章的备份域解锁用的也是 PWR。

### 16.1 PWR 管什么

PWR（Power Control）是电源管理外设，主要三件事：

1. **可编程电压监测器（PVD）**：监视 VDD 电压。当电压低于或高于设定阈值时产生中断，用来做「电压掉了我赶紧存数据」的紧急处理。
2. **低功耗模式管理**：睡眠、停止、待机三种。
3. **备份域写保护（DBP 位）**：解锁 RTC 和 BKP。

PVD 这个功能很实用：锂电池设备在电量低时要提前保存参数、关闭外设，别等电压掉到复位阈值以下——那时候芯片直接复位，什么都没存下来。

### 16.2 三种低功耗模式

![三种低功耗模式对比](assets/ch16-01.png)

| | 睡眠 Sleep | 停止 Stop | 待机 Standby |
| --- | --- | --- | --- |
| 进入方式 | `WFI` / `WFE` | SLEEPDEEP=1 + PDDS=0 + WFI | SLEEPDEEP=1 + PDDS=1 + WFI |
| 内核 | 停止 | 停止 | 停止 |
| 所有时钟 | **继续运行** | 全部关闭 | 全部关闭 |
| 1.8V 域 | 供电 | 供电 | **断电** |
| SRAM / 寄存器 | 保留 | 保留 | **丢失** |
| 唤醒源 | 任意中断 | 任意外部中断 / RTC | WKUP 引脚上升沿 / RTC 闹钟 |
| 唤醒后 | 从中断返回处继续 | 继续执行（但要重配时钟） | **等于复位，从 main 重跑** |
| 典型电流 | 几 mA | 十几 μA | 1~2 μA |

从上到下越来越省电，代价是恢复的代价越来越大。

**睡眠模式**：只是内核停了，外设时钟还在跑。省电有限，最大的好处是唤醒极快（几个时钟周期）。适合「等一个中断，但外设还得工作」的场景。

**停止模式**：所有时钟都关了，SRAM 和寄存器内容保留。唤醒后程序从进入低功耗的下一句继续跑，但**时钟被切回 HSI（8 MHz）**，必须重新配置。

**待机模式**：1.8V 域断电，SRAM 和寄存器全丢。唤醒等于复位，程序从 `main()` 第一行重新开始。

### 16.3 WFI 与 WFE

进入低功耗的指令有两条：

- **`WFI`（Wait For Interrupt）**：等到任意一个中断就醒。最常用。
- **`WFE`（Wait For Event）**：等到事件就醒。事件可以来自中断，也可以来自外设的事件线（不产生中断的那种）。

![WFI / WFE 进入不同模式的路径](assets/ch16-02.png)

这张图把三个模式的入口条件画清楚了：

```
执行 WFI/WFE
   ├─ SLEEPDEEP = 0 ─────────────→ 睡眠模式
   └─ SLEEPDEEP = 1
        ├─ PDDS = 0 ──→ 停止模式（电压调节器开 / 低功耗）
        └─ PDDS = 1 ──→ 待机模式
```

所以「进哪个模式」不是靠调不同的函数，而是靠**先改寄存器位，再执行同一条 `WFI`**。库函数只是把这些步骤包起来了。

### 16.4 三种模式的代码

**睡眠模式**：

```c
__WFI();     // 一句话，等中断唤醒
```

标准库和 HAL 都是这一句。醒来自动继续。

**停止模式**：

```c
// 1. 开 PWR 时钟
RCC_APB1PeriphClockCmd(RCC_APB1Periph_PWR, ENABLE);

// 2. 进入停止模式：电压调节器保持开启，用 WFI 进入
PWR_EnterSTOPMode(PWR_Regulator_ON, PWR_STOPEntry_WFI);

// 3. 唤醒后第一件事：重配时钟
SystemInit();     // 不加这句，系统跑在 8MHz HSI 上，串口全乱码
```

第 3 步是最容易忘的。停止模式关掉了所有时钟，唤醒后硬件默认切回内部 HSI（8 MHz）。如果程序里按 72 MHz 算好了波特率、定时器，唤醒后全部偏了——串口变乱码、定时器慢 9 倍。

> 坑：`SystemInit()` 会重新配置 PLL，但它不会重新配置你的外设。如果唤醒后不需要 72 MHz，也可以手动改 PLL；如果需要，调用 `SystemInit()` 之后还要检查一下外设的时钟配置是否还生效（大多数情况下是生效的，因为寄存器没丢）。

**待机模式**：

```c
// 1. 开 PWR 时钟
RCC_APB1PeriphClockCmd(RCC_APB1Periph_PWR, ENABLE);

// 2. 使能 WKUP 引脚唤醒（F1 默认 PA0，上升沿触发）
PWR_WakeUpPinCmd(ENABLE);

// 3. （可选）设一个 RTC 闹钟，作为定时唤醒源
RTC_SetAlarm(RTC_GetCounter() + 60);   // 60 秒后唤醒

// 4. 进入待机
PWR_EnterSTANDBYMode();
```

待机模式有个特别需要注意的行为：**唤醒等于复位**。

很多人的第一反应是「代码一直在循环跑」，其实不是 `while(1)` 在循环，而是芯片被反复复位、每次 `main()` 从头执行。所以待机模式下的程序结构要写成：

```c
int main(void)
{
    Init();
    DoSomeWork();        // 每次唤醒都做一遍

    PWR_EnterSTANDBYMode();   // 进待机，等下次唤醒（复位）
    while (1);                // 到不了这里
}
```

数据要跨唤醒保留，必须存到**备份域（BKP）**里——SRAM 已经断电了。

### 16.5 唤醒源

| 模式 | 能唤醒它的事件 |
| --- | --- |
| 睡眠 | 任意 NVIC 中断 |
| 停止 | EXTI 线的外部中断（按键、传感器）、RTC 闹钟、IWDG 复位 |
| 待机 | WKUP 引脚（PA0）上升沿、RTC 闹钟、NRST 复位、IWDG 复位 |

停止模式唤醒后，被触发的中断会正常执行；待机模式唤醒是复位，中断不执行，程序从头跑。

### 16.6 烧录时的坑

睡眠/停止模式下，SWD 调试口也可能被关掉，导致「程序烧不进去」。

现象：点下载，Keil 报「Cannot access target」。

解决办法：**按住复位键 → 点下载 → 看到开始烧录后松开复位键**。这样芯片一直保持在复位状态（低功耗代码还没跑），SWD 能连上。

不要一直按住不放，那样芯片始终在复位，烧录也进行不了。

> 坑：如果程序一上电就进停止模式，每次烧录都要按复位，非常痛苦。调试阶段可以先注释掉低功耗那几行，最后再打开。

### 16.7 实际怎么用

低功耗不是「越省越好」，要看场景：

**电池供电的采集节点**（比如每 10 分钟上报一次温度）

```
初始化 → 采一次数据 → 发出去 → 进待机 → RTC 闹钟 10 分钟后唤醒 → 复位重来
```

待机模式电流 1~2 μA，两节 5 号电池能撑一年以上。数据跨唤醒要存在 BKP 里。

**手持设备**（按一下亮屏几秒）

用停止模式：按键中断唤醒，屏幕亮，几秒无操作再进停止。恢复快，不用重新初始化所有外设。

**一直要响应的设备**（比如遥控接收）

用睡眠模式，甚至不睡。省电不是第一优先级，响应速度才是。

### 16.8 这一章容易错的地方

1. **停止模式唤醒后没重配时钟**，串口乱码、定时器全错。
2. **以为待机唤醒是继续执行**，实际是复位，`main` 从头跑。
3. **想用 SRAM 跨待机保存数据**，醒来数据全没了（要用 BKP）。
4. **唤醒源没配**，进去就出不来了，只能断电。
5. **调试时程序一上电就睡**，烧录不进去，要按复位。
6. **进低功耗前没关外设**，某些外设的时钟还开着，功耗降不下来。

---

## 第 17 章 看门狗

程序跑飞是嵌入式最头疼的问题之一。可能是一个指针越界，可能是某个 `while` 等一个永远不来的标志，可能是电磁干扰把寄存器打乱了。

看门狗就是给这种场景准备的：**一个必须定期喂的定时器，你不喂，它就把芯片复位。**

### 17.1 原理很简单

看门狗本质是一个**递减计数器**。启动以后它一直往下数，数到 0 就产生复位信号。程序正常运行时，要定期往「喂狗」寄存器写个值，把计数器重新装回去。

```
正常：计数器 1000 → 900 → … → 喂狗 → 1000 → 900 → …
异常：计数器 1000 → 900 → … → 0 → 复位
```

所以看门狗能防的是「程序卡住了」——卡住就不会喂狗，计数器数到 0，芯片重启。它防不了「程序跑得很欢但逻辑是错的」，那种要靠断言和日志。

STM32F103 有两个看门狗，用途不一样：

![独立看门狗与窗口看门狗对比](assets/ch17-01.png)

| | IWDG 独立看门狗 | WWDG 窗口看门狗 |
| --- | --- | --- |
| 时钟源 | **LSI（40 kHz 内部低速）** | PCLK1（36 MHz） |
| 是否独立 | 独立于主时钟，主时钟坏了它还在跑 | 依附于 APB1 |
| 计数器 | 12 位递减 | 7 位递减 |
| 超时范围 | 0.1 ms ~ 26.2 s | 113 μs ~ 58.25 ms |
| 喂狗方式 | 写键寄存器 `0xAAAA` | 直接写计数器 |
| 特殊之处 | 简单可靠 | **有窗口**：喂早了也会复位 |
| 用途 | 防止程序跑飞、死循环 | 要求任务在精确时间窗口内执行 |

### 17.2 独立看门狗（IWDG）

IWDG 用 LSI 40 kHz 时钟，经过预分频和 12 位递减计数器，超时时间：

```
T_IWDG = (4 × 2^PR) × (RL + 1) / 40kHz
```

其中：
- `PR` 是预分频系数（0~6，对应 4/8/16/32/64/128/256 分频）；
- `RL` 是重装值（0~4095）。

举几个实际值（LSI 按 40 kHz 算）：

![IWDG 超时时间表](assets/ch17-02.png)

| 预分频 | PR | 最短（RL=0） | 最长（RL=4095） |
| --- | --- | --- | --- |
| /4 | 0 | 0.1 ms | 409.6 ms |
| /16 | 2 | 0.4 ms | 1638.4 ms |
| /64 | 4 | 1.6 ms | 6553.6 ms |
| /256 | 6 | 6.4 ms | 26214.4 ms |

选参数的思路：**超时时间设成「正常运行时最长的喂狗间隔」的 2~3 倍**。留太少余量会误复位，留太多则故障时反应慢。

```c
void IWDG_Init(void)
{
    // 1. 开 LSI
    RCC_LSICmd(ENABLE);
    while (RCC_GetFlagStatus(RCC_FLAG_LSIRDY) == RESET);

    // 2. 解锁 IWDG（0x5555 写入键寄存器）
    IWDG_WriteAccessCmd(IWDG_WriteAccess_Enable);

    // 3. 预分频 /64，重装值 625 → 约 1 秒
    IWDG_SetPrescaler(IWDG_Prescaler_64);
    IWDG_SetReload(625);

    // 4. 先喂一次，然后启动
    IWDG_ReloadCounter();
    IWDG_Enable();
}

void IWDG_Feed(void)
{
    IWDG_ReloadCounter();    // 写 0xAAAA
}
```

算一下：64 × 626 / 40000 = 1.0016 秒。差不多 1 秒。

**IWDG 一旦启动就关不掉**，只有复位才能停。这是刻意的设计——防止程序「不小心」把看门狗关了。

> 坑：IWDG 用 LSI，而 LSI 的精度很差（出厂标称 40 kHz，实际可能在 30~50 kHz 之间，随温度和电压变化）。所以 IWDG 的超时时间只能当「大概」，不能当时钟用。要求精确计时请用 RTC 或定时器。

### 17.3 窗口看门狗（WWDG）

WWDG 多了一个约束：**喂狗不能太晚，也不能太早**。

![WWDG 的窗口与超时](assets/ch17-03.png)

```
T_WWDG = PCLK1 / 4096 / 预分频 × (T[5:0] + 1)
T_WIN  = PCLK1 / 4096 / 预分频 × (T[5:0] - W[5:0])
```

- `T[5:0]` 是计数器的初始值（6 位有效，最高位固定为 1，所以是 0x40~0x7F）；
- `W[5:0]` 是窗口值。

计数器从 `T` 往下减，减到 `0x3F` 就复位（**在 0x40 时还可以喂，减到 0x3F 就晚了**）。但如果计数器还在 `W` 之上（大于窗口值）时喂狗，也会立刻复位。

为什么要有「太早也不行」？因为这样能检测出**程序跑得太快**的情况——比如某个循环本来该执行 10 ms，结果因为时钟配置错了只跑了 1 ms，喂狗喂早了，WWDG 就会复位。IWDG 检测不出这种问题。

WWDG 还支持**提前唤醒中断（EWI）**：计数器减到 0x40 时先产生一个中断，你可以在中断里做最后一点收尾工作（保存数据），然后让它复位。这个功能在需要「复位前抢救数据」的场合很好用。

```c
void WWDG_Init(void)
{
    RCC_APB1PeriphClockCmd(RCC_APB1Periph_WWDG, ENABLE);

    WWDG_SetPrescaler(WWDG_Prescaler_8);     // 36MHz/4096/8 ≈ 1099Hz
    WWDG_SetWindowValue(0x50);               // 窗口上限
    WWDG_Enable(0x7F);                       // 计数器初值，同时启动

    WWDG_ClearFlag();
    WWDG_EnableIT();                         // 开提前唤醒中断
    NVIC_EnableIRQ(WWDG_IRQn);
}

void WWDG_IRQHandler(void)
{
    if (WWDG_GetFlagStatus() == SET)
    {
        WWDG_ClearFlag();
        // 这里可以保存关键数据
        WWDG_SetCounter(0x7F);   // 如果不想复位，重新装值
    }
}
```

### 17.4 喂狗要喂在「对」的地方

这是看门狗用得好不好的关键。

**错误做法**：在定时器中断里喂狗。

```c
void TIM3_IRQHandler(void)      // 每 1ms 进一次
{
    IWDG_Feed();                // 错！
}
```

如果主循环因为某个 bug 卡死了，定时器中断照样在跑，照样喂狗——看门狗完全失效。

**正确做法**：喂狗点要能代表「整个系统都活着」。

- 主循环末尾喂一次，说明主循环转了一圈；
- 或者每个关键任务都置一个标志，所有标志都置齐了才喂狗；
- 复杂系统可以做一个「任务健康检查表」：

```c
volatile uint8_t task_alive[3] = {0};

void FeedDog(void)
{
    if (task_alive[0] && task_alive[1] && task_alive[2])
    {
        IWDG_Feed();
        task_alive[0] = task_alive[1] = task_alive[2] = 0;
    }
}
```

哪个任务卡住了，对应的标志就不置位，狗就喂不上，系统复位。这才是看门狗该有的样子。

### 17.5 调试时先关掉

调试的时候单步执行，随便一个断点停几秒，看门狗就把芯片复位了，根本没法调。

两个办法：

- 调试阶段先不启动看门狗（`IWDG_Enable()` 注释掉）；
- 或者在调试器里设置「调试时冻结看门狗」（有些调试器支持）。

发布前一定要把看门狗打开——这是产品可靠性的底线，不是可选项。

### 17.6 这一章容易错的地方

1. **在中断里喂狗**，主循环死了也不复位，看门狗形同虚设。
2. **超时时间留的余量太小**，正常运行时偶尔误复位。
3. **以为 IWDG 用的是系统时钟**，其实是 LSI，精度差、频率低。
4. **启动 IWDG 后忘了喂**，程序一直在复位循环里跑。
5. **WWDG 喂早了**，表现为「莫名其妙总是复位」，其实是你喂太快。
6. **调试时被看门狗打断**，以为程序有问题。

---

## 第 18 章 项目实战：循迹小车

这是大一参加的第一个项目——24 年电赛的循迹小车，验收在 11 月 7 日。

技术上的东西前面各章都讲过了，这一章记的是**工程上真正会绊住你的那些事**：模块怎么分、数据怎么查、队伍怎么配合、代码怎么整理。这些比某个寄存器的位定义有用得多。

### 18.1 题目长什么样

小车要沿着地上的黑线跑，中途有几段特殊路径，一共分六个部分（六道题），按按键切换：

1. **盲走**：不看线，靠陀螺仪走直线到某点
2. **第一次识别黑线**：到线后停车、声光提示
3. **循迹 + 转弯**
4. **循迹中的特殊路段**
5. **附加题**：需要额外输入参数
6. **完整路径**

每次按键前进一题，所以主程序里就是「按键计数 → switch 进不同题」。总时长不能超过 15 秒，这个限制很要命——我们光 MPU6050 标定就花了 8 秒。

![循迹小车实物](assets/ch18-01.jpeg)

### 18.2 模块怎么分

| 模块 | 负责人思路 |
| --- | --- |
| 电机驱动 + PWM | 定时器输出，左右轮各一路 |
| 编码器测速 | TIM 编码器模式，10 ms 取一次增量 |
| 灰度传感器 | 7 路，读回一个 8 位状态 |
| MPU6050 | I2C 读姿态，yaw 用于走直线 |
| PID 调速 | 速度环，输出 PWM |
| 任务状态机 | 按键切题，每题一个函数 |

**我在这个项目里负责 MPU6050 驱动**，其余模块是队友写的，但调试的时候都摸了一遍。

现在回头看，一开始我想让 AI 直接把数据处理代码生成出来，图省事。后来还是自己手敲了一遍——**不敲一遍就不理解，不理解就调不动**。AI 给的代码能跑，但出了偏差你不知道该改哪一行。

### 18.3 MPU6050：我做的部分

核心是三个改进，前面第 10 章都讲过，这里说当时的思路。

**① 一次连读，别分六次读**

最初每个轴单独读一次，六次 I2C 事务。后来发现寄存器地址会自增，改成一次连读 14 个字节，用 for 循环塞进数组：

![用循环连读，减少读取时间](assets/ch10-01.png)

省下来的时间留给了姿态解算。这一步对精度的提升比我想的明显——因为六个轴基本是同一时刻的数据，姿态不会错位。

**② 静止零偏标定**

500 次采样、每次 4 ms，取平均当零偏：

![标定函数](assets/ch10-02.png)

不做这一步，车停着 yaw 也会慢慢转。做了之后，静止 10 秒漂不到 1°。

**③ 倾斜补偿**

`ψ̇ = (wy·sinφ + wz·cosφ) / cosθ`，把机体坐标系的角速度投影到地面坐标系：

![yaw 角速度的倾斜补偿](assets/ch10-03.png)

不补偿的话，车有一点装配倾斜，跑直线就会慢慢偏。补偿之后直道能走十几米不歪。

### 18.4 灰度传感器：用权重算出偏差

7 路灰度传感器，每个都有一个「黑线在中间」的判断。但只知道「有没有压线」不够，还要知道「偏了多少、往哪偏」。

办法是给每一路一个**权重**，从 -3 到 +3：

```
传感器：  S0   S1   S2   S3   S4   S5   S6
权重：   -3   -2   -1    0   +1   +2   +3
```

哪几路检测到黑线，就把对应的权重加起来除以个数，得到一个「偏差值」。偏差为正说明线偏右，为负说明偏左，为 0 说明在中间。

```c
float Sensor_GetError(void)
{
    uint8_t s[SENSOR_NUM];
    int sum_weight = 0, active_cnt = 0;

    Sensor_ReadArray(s);

    for (i = 0; i < SENSOR_NUM; i++)
    {
        if (s[i] != 0u)
        {
            sum_weight += weight[i];
            active_cnt++;
        }
    }

    if (active_cnt == 0) return 0.0f;    // 全白，丢线了，返回 0

    return (float)sum_weight / (float)(active_cnt * 3);   // 归一化到 ±1
}
```

![灰度权重与误差计算](assets/ch18-04.png)

这个偏差直接喂给转向 PID，输出差速量，左右轮的 PWM 一加一减，车就转回来了。

除以 `active_cnt * 3` 是为了归一化：压线的传感器个数不同，权重和的范围也不同，归一化之后 PID 参数不用跟着变。

### 18.5 任务状态机

六道题用一个 `switch` 管：

![任务执行状态机](assets/ch18-02.png)

```c
uint8_t step = 0;
stop();          // 上电先停住
LED_ON();

while (1)
{
    if (Key_Scan(20) != 0)                 // 按键按下
    {
        while (Key_IsDown()) HAL_Delay(10); // 等松手
        HAL_Delay(50);                      // 消抖

        step++;
        LED_OFF();
        stop();

        switch (step)
        {
            case 1: problem1(); break;
            case 2: mpu_recalibrate(250); problem2(); break;
            case 3: mpu_recalibrate(250); problem3(); break;
            case 4: mpu_recalibrate(500); problem4(); break;
            case 5: /* 需要额外输入，按两下 */
                    while (Key_Scan(20) != 1) HAL_Delay(10);
                    bonus_input();
                    wait_key_start();
                    mpu_recalibrate(500);
                    problem5();
                    break;
            case 6: mpu_recalibrate(500); problem6(); break;
            default: break;
        }

        stop();
        voice_light();                      // 统一声光提示
    }
    HAL_Delay(10);
}
```

几个设计考虑：

- **每题开始前重新标定 MPU**。因为上一题跑完车是热的，零偏变了。标定次数按题目长度给，短的 250 次，长的 500 次。
- **声光提示统一放在 switch 外面**，避免每个 `problemX()` 里都写一遍。
- **状态机的好处**：一眼能看出「现在在第几步、上一步是什么、下一步该干什么」。比一堆 if-else 好维护得多。

> 坑：`while (Key_Scan(20) != 1) HAL_Delay(10);` 这种死等写法在演示时很危险——万一按键接触不良，程序就永远停在这儿，现场没法救。后来我们改成了带超时的等待。

### 18.6 转弯和平走

转弯是借鉴盲走代码粗略写的：

![原地转弯](assets/ch18-03.png)

```c
void spot_turn(int16_t speed_left, int16_t speed_right, float target_yaw)
{
    target_yaw = 30.65f;    // 这里写死了目标角度，其实应该用参数
    float error = target_yaw - GetYaw();

    if (error > 0) { SpeedLoop_Update(-speed_left, speed_right); return; }
    if (error < 0) { SpeedLoop_Update(speed_left, -speed_right); return; }
}
```

问题也很明显：`target_yaw` 写死成 30.65，参数传进来没用上；没有「转到就停」的退出条件。这是赶时间留下的坑，后来复现的时候才改。

`A_Straight()` 也是类似情况——设计上是「走直线到某个点」，但实现不完整。

### 18.7 11 月 18 日复现时补的几件事

验收后两周重新看代码，把当时没搞明白的几个点补上了。

**① PWM 的 PSC 要小、ARR 要大**

要让占空比调得细，就得让 ARR 大（分辨率 = 1/(ARR+1)）；PSC 只负责把频率降到合适的范围。所以配置顺序是：先按目标频率算 PSC，剩下的都给 ARR。

定时中断反过来——只要时间准，不在乎分辨率，PSC 和 ARR 怎么分都行。

**② 方向判断用 DIR 位**

编码器模式下，`TIM_CR1` 的 DIR 位由硬件自动维护，正转是 0、反转是 1：

![用 DIR 位判断方向](assets/ch09-04.png)

```c
if ((TIM3->CR1 & TIM_CR1_DIR) != 0) speedData.rpm_l = -speedData.rpm_l;
if ((TIM4->CR1 & TIM_CR1_DIR) != 0) speedData.rpm_r = -speedData.rpm_r;
```

这个位是现成的硬件信息，不用自己拿两次 CNT 相减去猜方向。

**③ 用 DWT 算 Δt**

积分要用真实的时间间隔，所以开了内核的周期计数器：

![DWT 计时初始化](assets/ch18-05.png)

```c
void MPU6050_DwtInit(void)
{
    if (!(CoreDebug->DEMCR & CoreDebug_DEMCR_TRCENA_Msk))
    {
        CoreDebug->DEMCR |= CoreDebug_DEMCR_TRCENA_Msk;   // 使能跟踪
    }
    DWT->CYCCNT = 0;
    DWT->CTRL |= DWT_CTRL_CYCCNTENA_Msk;                  // 开启周期计数
}
```

`DWT->CYCCNT / 72` 就是微秒数。比用「以为的 10 ms」准得多。

### 18.8 复盘：四条最值钱的经验

**① 一定要有串口打印数据**

这条是我们用一次故障换来的。

灰度传感器某一路失效了，但故障表现很奇怪：传感器的 LED 正常闪，看着完全没问题，是循迹的时候车突然往一边偏才发现不对。最后靠串口把 7 路状态打出来，才定位到某一路一直是 0。

**传感器的指示灯只告诉你「它通电了」，不告诉你「它读对了」。** 只有数据能。

所以：工程里凡是涉及数据的地方，都留一路串口能把数据打出来。这个成本很低，收益极高。

**② 排查问题要逐层缩小范围，别直接问 AI**

遇到问题时，先自己想清楚「错误大概在哪一层」：是硬件接线？是驱动读数？是算法？是参数？

范围缩小到一个函数、几行代码，再去查，效率高得多。直接扔给 AI 说「车不听话」，它只能给你一堆可能性，你还得一个个试。

**③ 团队要早沟通**

这次出了个很典型的问题：硬件同学设计的主控板型号，和我们软件需要的型号不一致，最后我们只能用他的分电板，主控换回自己画的。

问题不在谁对谁错，在于**一开始没统一**。项目启动时应该先把这些定下来：主控型号、引脚分配、供电方案、通信协议。改一次的成本，比一开始多聊十分钟高得多。

**④ 工程文件要整理**

我们这次的模块驱动文件分得还行（`motor.c`、`encoder.c`、`mpu6050.c`），但「把模块拼成功能」的那一层很乱，尤其 `main.c` 里塞了一堆不相干的函数。

后果很直接：验收那天早上，本该打串口数据检查一遍，我找不到相关函数在哪个文件，最后等写这段的同学来了才打出来。

整理的规矩其实很简单：

```
Project/
├── Hardware/       外设驱动，一个外设一对 .c/.h
├── System/         延时、串口打印、系统时钟
├── App/            业务逻辑：循迹、PID、状态机
└── User/
    └── main.c      只做初始化 + 主循环调度，越短越好
```

`main.c` 超过 200 行就该考虑往外拆了。

### 18.9 还没解决的问题

复现的时候列了一份疑问清单，有些到现在还没完全想明白，先记着：

- `task.c` 里的 `current_task` 默认是 `TASK_RUN_PROBLEM_1`（盲走），第一次识别黑线的代码在 `sensor.c` 里似乎没写，那是在哪儿判断的？
- 原地转弯函数里 `target_yaw` 写死，参数传进来没用上，是有意的还是漏了？
- `A_Straight()` 到底只是「直走」还是「走到指定点」？函数体没实现完整。
- `task.c` 和 `action.c` 的职责边界在哪：一个写执行步骤，另一个写什么？

这些问题留着，下次复现的时候逐个解决。

### 18.10 写在最后

这是我参与的第一个项目。说实话我付出的不够——只写了 MPU6050 一个驱动，加上一起调试。但这个过程让我看清了差距：从「能写一个外设驱动」到「能独立带一个项目」，中间还有很多东西要补。

也感谢当时的队友，最后确实一起把车做出来了。

*（待续）*

---

#课程/单片机 #STM32 #笔记/复习 #GPIO #PWM #ADC #USART #I2C #SPI #DMA #PID #编码器 #MPU6050 #VL53L0X #FLASH #RTC #低功耗 #看门狗 #循迹小车
