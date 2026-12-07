# my_quad —— 我的四轴飞行器项目

> 这是**你自己的项目**的家。从第 3 课外设 demo 开始，每节课的代码都放进来，
> 12 课学完，这里自然长成完整的飞控工程。分层结构与命名规范沿用参考项目，便于对照。

## 目录分层（与参考项目同构）

| 层 | 目录 | 放什么 | 命名前缀 |
|---|---|---|---|
| 应用层 | `Fly_Control/App/` `Remote_Control/App/` | 任务调度、飞行逻辑、通信协议、数据处理、显示 | `App_xxx` |
| 算法层 | `Common/` | 姿态解算、PID、滤波、配置、调试 | `Com_xxx` |
| 驱动层 | `Interface/` | 每个器件一个文件夹：传感器、无线、电机、LED、OLED、摇杆 | `Inf_xxx` |
| 板级 | `Core/` | CubeMX 生成的初始化（**不要手改**，重新生成会覆盖） | `MX_xxx` |
| 内核 | `Middleware/FreeRTOS` | FreeRTOS 内核与 `FreeRTOSConfig.h` | — |
| 文档 | `docs/` | 参数表、问题清单、测试记录 | — |

## 课程代码落位表（哪节课的代码放哪里）

| 课 | 代码去向 |
|---|---|
| 第 1 课 双任务点灯 | `Fly_Control/App/task/`（任务骨架雏形） |
| 第 2 课 FreeRTOS 实验 | `App/task/` + 实验性小任务 |
| 第 3 课 PWM/UART | `Interface/motor/`、`Common/debug/`（printf 封装） |
| 第 4 课 I2C/SPI/ADC | `Interface/mpu/`（I2C 扫描）、`Interface/radio/`（SPI 回环） |
| 第 5 课 MPU6050 | `Interface/mpu/Inf_mpu6050.*` |
| 第 6 课 VL53L1X | `Interface/vl53l1x/`（ST API + 封装） |
| 第 7 课 SI24R1 | `Interface/radio/Inf_xxx.*` + `App/communication/`（帧协议） |
| 第 8 课 任务框架 | `App/task/App_Task.*`（正式版任务表） |
| 第 9 课 姿态解算 | `Common/imu/` + `Common/util/`（滤波） |
| 第 10 课 串级 PID | `Common/pid/` + `App/flight/`（混控） |
| 第 11 课 定高 | `App/flight/`（高度 PID） |
| 第 12 课 集成 | `Common/config/`（参数）、`docs/`（测试记录） |

## 规矩（写代码前读一遍）

1. **Core/ 不手写**：CubeMX 生成；自己的代码只放 USER CODE 区或自建文件
2. **命名**：驱动 `Inf_`、算法 `Com_`、应用 `App_`，文件名与参考可对照但**代码自己写**
3. 每个功能**先跑通再入库**：课上验收通过的代码才提交进来
4. `docs/问题清单.md`：每个坑一行（现象/原因/解法）——第 12 课的毕业资产
5. `docs/参数表.md`：PID 参数每次修改都记录（版本号 + 日期 + 效果）

## 从参考项目"抄"什么、不抄什么

- ✅ 抄：目录结构、分层思想、函数职责划分、注释风格
- ✅ 改：校验和 bug（`sum>>24`）、OLED_CS 引脚冲突（改 PB9）、失联处置（缓降）
- ❌ 不抄：参数值（PID 参数要自己调）、直接覆盖粘贴（敲一遍才长在手上）

## Keil 工程组织（第 3 课起动手前看，10 分钟）

### 推荐做法：CubeMX 工程直接生成在 my_quad 里

CubeMX → Project Manager → Project Location 选 `my_quad/Fly_Control`（遥控板对应
`my_quad/Remote_Control`）→ 生成后目录天然就长在骨架里，`Core/`、`Drivers/` 是生成物。

### Keil 里建 4 个 Group（对应分层）

Project 窗口右键 → Add Group，建 `App`、`Common`、`Interface`、`User`；
每个 Group 右键 → Add Existing Files，把对应目录的 `.c` 加进去。

| Group | 加什么文件 |
|---|---|
| App | `App/task/`、`App/flight/`、`App/communication/` 的 .c |
| Common | `Common/` 各子目录的 .c |
| Interface | `Interface/` 各器件目录的 .c |
| User | 你实验用的零散 main 代码（正式代码别堆这） |

### 两条必设的路径规则

1. **Include Paths**（Options for Target → C/C++）：把 `App/`、`Common/`、`Interface/`
   各层目录都加进去，否则 `#include "Inf_xxx.h"` 找不到
2. **USER CODE 区**：CubeMX 重新生成只保留 `/* USER CODE BEGIN/END */` 之间的代码，
   **区外手写代码会被覆盖**——自建文件（Interface/Common 下的）完全不受影响，所以正式代码放自建文件

### 新手三大坑

| 现象 | 原因 | 解法 |
|---|---|---|
| 写了代码没效果 | 新 .c 没加进任何 Group | Add Existing Files 加进去 |
| 编译报找不到头文件 | Include Paths 没加该层目录 | 按上面第 1 条补齐 |
| CubeMX 重生成后代码消失 | 手写代码在 USER CODE 区外 | 挪进自建文件或 USER 区 |
