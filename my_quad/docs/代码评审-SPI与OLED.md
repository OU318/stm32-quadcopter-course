# 代码评审 · SPI_myself 与 OLED 实验（2026-11-15）

> 结论：两个实验都超出课程要求，学员已具备"读数据手册→写驱动"的能力。
> 本清单是迁移进 `my_quad` 时的改进项，做完打勾。

## SPI_myself（W25Qxx 类 Flash 驱动）

**做得好的**：CS 手动时序、写使能、忙状态轮询 `(sr & 0x01) && (--timeout)`、页写/连续读、128B 回读校验、自定义 `DebugUartPrintf`（va_list）。

- [ ] **抽层**：驱动从 `main.c` 挪到 `Interface/`（如 `Interface/spi_flash/Inf_w25qxx.c`），main 只调用
- [ ] **安全**：`vsprintf` → `vsnprintf(buf, sizeof(buf), fmt, ap)`，防栈溢出
- [ ] **效率**：读操作改"拼发送缓冲 + 一次 `HAL_SPI_TransmitReceive`"，减少 HAL 调用开销（对 SI24R1 同样适用）
- [ ] **命名**：`Inf_` 前缀，与参考项目对照
- [ ] **超时**：忙等待的 timeout 初值要有明确依据（如 100ms@主频），并记录

## OLED（SSD1306/1315，软件 I2C）

**做得好的**：软件 I2C 完整实现（Start/Stop/SendByte）、显存 + Refresh、字符/字符串/数字/有符号/十六进制显示。

- [ ] **延时标定**：软件 I2C 的延时小循环依赖主频；换 72MHz 后必须重标定（或改 `__NOP`/DWT 精确延时），否则刷屏异常
- [ ] **抽层**：`oled.c/h` 直接放进 `Remote_Control/Interface/oled/`（遥控器用）
- [ ] **接口**：显示函数保持 `OLED_ShowString/Num` 这一层，不要在 main 里直接写显存
- [ ] **刷新策略**：只在数据变化时 `OLED_Refresh()`，避免每 7ms 全屏刷（遥控器 displayTask 周期 7ms）

## 课程衔接

| 你的经验 | 直接对应 |
|---|---|
| SPI Flash 命令/地址/忙等待 | 第 7 课 SI24R1（寄存器读写，更简单） |
| 软件 I2C 时序 | 第 5 课 MPU6050（硬件 I2C） |
| OLED 显存/字符渲染 | 遥控器显示（参考项目 App/display） |

## 采购调整

OLED 推荐 **I2C 4 针**（已有驱动），SPI 7 针二选一。已更新采购清单。
