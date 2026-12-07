# 第 3 课 · 外设打底 ①：PWM + UART

> 前置：第 2 课验收过关。本课两个外设是后面用得最狠的：PWM 直接驱动电机，UART 是你唯一的"眼睛"。
> 用现有开发板即可，不需要新硬件。

---

## 第一部分 · PWM：先替电机把信号练熟

### 1. 讲：PWM 三个参数的数学（必须当堂会算）

PWM 就是"快速开关，靠占空比等效出电压"。三个旋钮：

- **PSC（预分频）**：把 72MHz 主频砍几刀 → 计数时钟 = 72MHz/(PSC+1)
- **ARR（重装值）**：数多少下算一个周期 → PWM 频率 = 计数时钟/(ARR+1)
- **CCR（比较值）**：一个周期里高电平占几下 → 占空比 = CCR/(ARR+1)

**对照参考项目**（`Fly_Control/Core/Src/tim.c`）：`PSC=4-1, ARR=1000-1`：

```
计数时钟 = 72MHz / 4 = 18MHz
PWM 频率 = 18MHz / 1000 = 18kHz        ← 电机驱动的标称频率
占空比   = CCR / 1000                   ← 所以电机速度范围是 0~1000
```

> 这就是"为什么电机速度是 0~1000"的出处，混控代码里的 `LIMIT(x,0,1000)` 也源于此。

### 2. 做：实验 3-1 电机 PWM 彩排（用 LED 替身）

1. CubeMX：PA0 → `TIM2_CH1`（在 Pinout 里选 `TIM2_CH1`，或先选 `PWM Generation CH1`）；时钟树保持 72MHz
2. **TIM2 → Parameter Settings 逐项设置**：

   | 参数 | 设置值 | 说明 |
   |---|---|---|
   | Clock Source | Internal Clock | 用内部时钟 |
   | Channel1 | PWM Generation CH1 | |
   | Prescaler (PSC) | **4-1** | 72MHz ÷ 4 = 18MHz 计数时钟 |
   | Counter Mode | Up | 向上计数 |
   | Counter Period (ARR) | **1000-1** | 18MHz ÷ 1000 = **18kHz** |
   | Pulse (CCR 初值) | **0** | ⚠️ 上电占空比 0，LED 不亮/电机不转，安全 |
   | CH Polarity | High | 高电平有效 |
   | Auto-reload preload | **Enable** | 改 ARR 时下周期生效，无毛刺 |
   | GPIO speed（引脚） | **High** | PWM 边沿要陡；在 GPIO 设置里改 |

   > 算错提醒：TIM2 在 APB1（36MHz），但**定时器时钟是 72MHz**（APB1 分频≠1 时×2），所以按 72MHz 算。
3. 生成代码，在 main 里启动并扫描占空比：

```c
HAL_TIM_PWM_Start(&htim2, TIM_CHANNEL_1);
uint16_t duty = 0;
while (1) {
    __HAL_TIM_SetCompare(&htim2, TIM_CHANNEL_1, duty);
    duty = (duty + 50) % 1000;   // 0→950 循环，LED 渐亮渐灭
    osDelay(200);
}
```

### 3. 验

- [ ] LED 亮度随占空比平滑变化（不是闪，是"变亮"）
- [ ] 口算：PSC=71、ARR=999 时 PWM 频率多少？（答：72MHz/72/1000 = **1kHz**）
- [ ] 能说出电机速度 0~1000 和 ARR=999 的关系

### 4. 排错

| 现象 | 原因 | 解决 |
|---|---|---|
| 引脚没有波形 | 忘了 `HAL_TIM_PWM_Start` | 检查启动调用 |
| LED 只是常亮/常灭 | 频率太高或 CCR 没变 | 先把 ARR 调成 10000 用慢速看变化 |
| 频率不对 | 时钟树 HCLK 不是 72MHz | 回 Clock Configuration 检查 |

---

## 第二部分 · UART：给你的眼睛接上

### 1. 讲

UART 是异步串口：TX/RX 交叉相连、共地、约定波特率（115200 8N1）。调试三件套：
**printf 重定向**（打印）、**中断收**（收命令）、**帧解析**（下一课 2.4G 协议的雏形）。

### 2. 做

**实验 3-2：printf 重定向**

1. CubeMX：USART1 → Mode `Asynchronous`；**逐项参数**：

   | 参数 | 设置值 |
   |---|---|
   | Baud Rate | **115200** |
   | Word Length | 8 Bits |
   | Parity | None |
   | Stop Bits | 1 |
   | Data Direction | Receive and Transmit |
   | Over Sampling | 16 |
   | Hardware Flow Control | None |
   | 引脚 | PA9=TX、PA10=RX（接 USB-TTL 时 **TX↔RX 交叉**） |
2. Keil → Options for Target → Target 页 → 勾选 **Use MicroLIB**（不勾 printf 不动，经典大坑）
3. 加重定向代码：

```c
#include <stdio.h>
int fputc(int ch, FILE *f) {
    HAL_UART_Transmit(&huart1, (uint8_t *)&ch, 1, 100);  // 逐字节发给串口
    return ch;
}
```

4. main 里循环打印：

```c
uint32_t cnt = 0;
while (1) {
    printf("hello quad %lu\r\n", cnt++);
    osDelay(500);
}
```

USB-TTL 接 PA9(TX)→模块 RX、PA10(RX)→模块 TX、GND 共地，串口助手 115200 打开。

**实验 3-3：迷你帧解析（2.4G 帧协议的预演）**

收 3 字节小帧：`0x55 0xAA CMD`，CMD=0x01 开灯、0x02 关灯，其余丢弃。轮询版状态机：

```c
uint8_t rx, state = 0;
while (1) {
    if (HAL_UART_Receive(&huart1, &rx, 1, 10) == HAL_OK) {  // 等 10ms 收 1 字节
        switch (state) {
            case 0: if (rx == 0x55) state = 1; break;        // 找帧头第 1 字节
            case 1: state = (rx == 0xAA) ? 2 : 0; break;     // 帧头第 2 字节，不对回 0
            case 2:                                          // 收到 CMD
                if (rx == 0x01) HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_RESET);
                if (rx == 0x02) HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_SET);
                state = 0;
                break;
        }
    }
}
```

用串口助手的"十六进制发送"发 `55 AA 01`，灯亮；发 `55 AA 02`，灯灭；乱发 `55 00` 不应有反应。

### 3. 验

- [ ] printf 输出正常（MicroLIB 陷阱已趟过）
- [ ] 按帧控制灯成功；**乱发数据不误动作**（这是帧校验的意义）
- [ ] 能说出状态机为什么收到 `0x55` 后还要等 `0xAA`

### 4. 排错

| 现象 | 原因 | 解决 |
|---|---|---|
| printf 毫无输出 | 没勾 MicroLIB / fputc 写错文件 | 查 Target 选项；确认写的是 `fputc` |
| 乱码 | 波特率不一致 / 只接了 TX 没共地 | 两端都 115200；GND 对 GND |
| 丢字节 | 轮询超时太短 | 本实验 10ms 足够；正式代码用中断+环形队列（第 7 课讲） |

---

## 验收清单（向老师汇报用）

- [ ] 实验 3-1 PWM 灯光渐变 + 口算频率正确
- [ ] 实验 3-2 printf 输出截图
- [ ] 实验 3-3 帧控灯 + 乱发不误动作
- [ ] 一句话解释：为什么参考项目用 18kHz 而不是 1kHz 驱动电机？（提示：电机啸叫）

## 课后思考

1. 电机混控算出来的速度可能为负（PID 输出有正有负），进 `SetCompare` 前为什么要 `LIMIT(x,0,1000)`？
2. 实验 3-3 的状态机思路，搬到 2.4G 的 18 字节帧上，`case 2` 要变成什么样？（预告第 7 课）

**参考答案**

1. 比较值必须落在合法区间 [0, ARR] 内；负值按无符号比较会变成极大数 → 占空比异常甚至全速，超 1000 也会被截断成错误值。限幅既保证 PWM 合法，也是安全兜底（防止 PID 失控直接让电机全速）。
2. `case 2` 不再是"收一个 CMD"，而是**收完整帧**：按长度字段判断收齐 18 字节 → 校验 3 字节帧头 → 校验和/CRC → 解析 THR/YAW/PIT/ROL（大端拼 16 位）→ 清失联计数 → 进解锁状态机。核心变化：从"单字节命令"升级为"整帧解析"。
