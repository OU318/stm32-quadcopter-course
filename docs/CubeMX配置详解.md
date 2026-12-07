# CubeMX 配置详解（逐项参数 · 每个工程通用）

> 用法：建工程时对照本页逐项设；带 ⚠️ 的是最容易设错/最影响现象的参数。
> 各课（第 1/3/4/7/8 课）的"做"环节里已内联同样的参数表，本页是**跨课速查版**。
> 本页对应第 1、3、4、8 课的 CubeMX 操作。

## 0. 全局设置（每个工程都做）

| 位置 | 参数 | 设置 | 说明 |
|---|---|---|---|
| SYS | Debug | **Serial Wire** | 不选则 ST-Link 连不上芯片 |
| RCC | HSE | Crystal/Ceramic Resonator | 板上有 8MHz 晶振就选它；没有选 BYPASS 或干脆用 HSI |
| Clock Configuration | HCLK | **72 MHz** | F103 上限；填完点修复提示 |
| Clock Configuration | APB1 | 36 MHz（/2） | 定时器时钟仍是 72MHz |
| Clock Configuration | ADC Prescaler | /6 → 12 MHz | ADC 时钟上限 14MHz，别超 |
| Project Manager | Toolchain/IDE | MDK-ARM | Keil |
| Project Manager | Code Generator | 勾 *.c/*.h 分开生成* | 分层干净，好找文件 |

## 1. GPIO 输出（LED，第 1/2 课）

| 参数 | 设置 | 为什么 |
|---|---|---|
| GPIO output level | ⚠️ **Low 或 High（上电默认电平）** | 上电瞬间就输出这个电平。Blue Pill 的 PC13 LED 是**低电平点亮**：设 Low = 上电就亮；想上电不亮就设 **High** |
| GPIO mode | **Output Push Pull** | 推挽能输出高/低；开漏（Open Drain）只能拉低、要外加上拉，LED 用不着 |
| GPIO Pull-up/Pull-down | No pull-up and no pull-down | 输出引脚不需要上下拉 |
| Maximum output speed | **Low**（默认） | LED 不须高速，Low 噪声小；以后驱动 MOS/SPI 才用 High |
| User Label | LED_PC13 / LED_PA1 | 生成宏名，代码写起来可读 |

> 板载 LED 极性：蓝 Pill 是 **PC13 低电平亮**（共阳极经电阻到 3.3V）。若你的板子相反，现象反着看即可，不影响实验结论。

## 2. GPIO 输入（按键 / nRF IRQ）

| 参数 | 设置 |
|---|---|
| GPIO mode | Input |
| Pull-up/Pull-down | 按键对地选 **Pull-up**；对 VCC 选 **Pull-down** |
| 备注 | 机械按键必须软件消抖（20ms 判断） |

## 3. 定时器 PWM（TIM2/TIM3，第 3 课）

| 参数 | 设置 | 说明 |
|---|---|---|
| Clock Source | Internal Clock | |
| Channel | PWM Generation CH1（CH2 同理） | 每通道独立 |
| Prescaler | **4-1** | 72MHz / 4 = 18MHz 计数 |
| Counter Mode | Up | |
| Counter Period (ARR) | **1000-1** | 18MHz / 1000 = **18kHz** |
| Pulse（CCR 初值） | **0** | 上电占空比 0，电机不转（安全） |
| CH Polarity | High | 高有效 |
| Auto-reload preload | **Enable** | 改 ARR 时下一周期生效，无毛刺 |
| GPIO speed | High | PWM 边沿要陡 |

> ⚠️ 别把 PSC/ARR 算成"72MHz/1000"——TIM2/TIM3 挂在 APB1（36MHz），但**定时器时钟是 72MHz**（APB1 分频≠1 时×2），所以才用 72MHz 算。

## 4. USART（调试串口，第 3 课）

| 参数 | 设置 |
|---|---|
| Mode | **Asynchronous** |
| Baud Rate | **115200** |
| Word Length | 8 Bits |
| Parity | None |
| Stop Bits | 1 |
| Data Direction | Receive and Transmit |
| Over Sampling | 16 |
| Hardware Flow Control | None |
| 引脚 | USART1：PA9=TX、PA10=RX（接 USB-TTL 的 RX/TX **交叉**接） |

## 5. I2C（MPU6050 / VL53L1X，第 4/5/6 课）

| 参数 | 设置 |
|---|---|
| Mode | **I2C** |
| Speed Mode | Standard Mode（100kHz）；熟练后可 Fast Mode 400kHz |
| 7-bit Address | 默认 |
| 引脚 | I2C1：PB6=SCL、PB7=SDA；I2C2：PB10/PB11 |
| 备注 | 模块自带 4.7k 上拉；杜邦线 <20cm |

## 6. SPI（SI24R1，第 7 课）

| 参数 | 设置 | 说明 |
|---|---|---|
| Mode | **Full-Duplex Master** | |
| Data Size | 8 Bits | |
| First Bit | MSB First | |
| Prescaler | **16**（先慢） | 稳定后改 4，SPI2 时钟 9MHz |
| Clock Polarity / Phase | **Low / 1Edge** | 即 **Mode 0**，nRF24/SI24R1 用这个 |
| NSS | **Software** | CS 用普通 GPIO 手动控制 |
| 引脚 | SPI1：PA5=SCK、PA6=MISO、PA7=MOSI；SPI2：PB13/PB14/PB15 | |

## 7. ADC + DMA（摇杆 / 电池，第 4 课）

| 参数 | 设置 | 说明 |
|---|---|---|
| Scan Conversion Mode | **Enable** | 多通道轮流采 |
| Continuous Conversion Mode | **Enable** | 连续采不停 |
| Number of Conversion | 4（有几个通道填几） | |
| External Trigger | Software start | |
| Data Alignment | **Right** | 12 位放低位 |
| Sampling Time | **55.5 Cycles** | 信号源内阻高时更稳 |
| Rank | 通道 0→Rank1 … 3→Rank4 | 顺序决定 DMA 数组下标 |
| DMA | ADC1 → DMA1_CH1：**Circular、Half Word、Memory Increment** | 循环搬进数组，CPU 不参与 |
| 引脚 | ADC1_IN0=PA0、IN1=PA1、IN2=PA2、IN3=PA3 | |

## 8. FreeRTOS（第 1/2/8 课）

| 参数 | 设置 |
|---|---|
| Interface | **CMSIS_V2** |
| TICK_RATE_HZ | 1000 |
| TOTAL_HEAP_SIZE | 12 KB（参考项目值） |
| MAX_PRIORITIES | 32（默认） |
| 说明 | 不用在 GUI 里建任务，代码里 `osThreadNew` 即可 |

## 9. 生成后检查

- [ ] `main.c` 里有 `MX_xxx_Init()` 调用（外设初始化）
- [ ] 引脚 Label 生成了宏（如 `LED_PC13_Pin`）
- [ ] `USER CODE BEGIN/END` 区可以写自己的代码
- [ ] 编译 0 Error 后，点灯/外设现象正常
