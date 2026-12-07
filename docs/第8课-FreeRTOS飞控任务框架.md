# 第 8 课 · FreeRTOS 飞控任务框架（把外设装进调度器）

> 前置：第 2 课 FreeRTOS 实验 + 第 5~7 课外设驱动全部通过。
> 本课把零散的外设代码组装成**参考项目的飞控骨架**——这是"demo 集合"变成"系统"的分水岭。
> 参考代码：`Fly_Control/App/task/App_Task.c`、`Remote_Control/App/task/App_Task.c`、`Middleware/FreeRTOS/FreeRTOSConfig.h`。

---

## 1. 讲：飞控软件的三条设计法则

**法则一：按"周期"划分任务，实时性越高优先级越高。**

参考项目飞控板任务表（背下来）：

| 任务 | 周期 | 优先级 | 栈(字) | 干什么 |
|---|---|---|---|---|
| flightTask | **4ms** | 8 | 256 | 读传感器→滤波→解算→PID→混控→PWM（心脏） |
| communicationTask | 6ms | 8 | 256 | 收 2.4G 帧→解析→失联/解锁状态机 |
| ledTask | 50ms | 2 | 128 | 状态灯（最不重要，优先级最低） |
| startTask | 一次性 | 10 | 128 | 创建完上面三个任务就 `vTaskDelete(NULL)` 自杀 |

遥控器板：communicationTask 6ms/prio8、joystickTask 10ms/prio7、keyTask 50ms/prio7、displayTask 7ms/prio7。

**法则二：固定周期用 `vTaskDelayUntil`（第 2 课实验 2-3 的结论）。**
飞控 4ms 心跳误差不许累积，否则 dt 错 → PID 全错。

**法则三：共享数据要么进临界区，要么走队列。**
参考代码用全局结构体（`JoyStick`、`GyroAccel`、`EulerAngle`）+ `taskENTER_CRITICAL()` 包住 SPI 收发和 MPU 读取。临界区会**关中断**——只包必要的几行，出来越快越好。

> 读代码要点：`startTask` 模式叫"**启动任务**"——调度器跑起来之后才创建业务任务（此时才能安全用 xTaskCreate），创建完自杀释放资源。参考 `App_Task_FreeRTOSStart` 的顺序：debug→外设模块初始化→创建 startTask→`vTaskStartScheduler()`。

## 2. 做

### 实验 8-1：组装飞控骨架

把前面课的代码各就各位（照参考 `flightTask` 的 8 步注释抄结构）：

```c
void flightTask(void *arg)
{
    uint32_t pre = osKernelGetTickCount();
    float dt = 4 / 1000.0f;            // 固定周期 4ms
    while (1) {
        // 1.读传感器并滤波（第 5 课代码）
        // 2.姿态解算（第 9 课，先空着打印原始值）
        // 3.姿态 PID（第 10 课）
        // 4.混控输出 PWM（第 3 课代码）
        // 5.读高度（第 6 课）
        // 6~7.高度 PID（第 11 课）
        // 8.安全检查后输出电机（解锁状态，先恒为"锁定"）
        osDelayUntil(pre += 4);        // 4ms 心跳（V2：传绝对 tick）
    }
}

void communicationTask(void *arg)      // 第 7 课代码装进来
{
    uint32_t pre = osKernelGetTickCount();
    while (1) {
        // 收帧→帧头校验→解析→失联计数→解锁状态机
        osDelayUntil(pre += 6);
    }
}
```

各任务**先不接控制算法**，只做"读取 + printf/翻转 GPIO"，把骨架跑稳再填肉。

### 实验 8-2：周期与抖动测量（验收的关键动作）

每个任务入口翻转一个 GPIO（PA1/PA2/PA3 分给三个任务），逻辑分析仪/示波器测：
- 飞控任务周期 4ms，**抖动 ≤ ±0.5ms**
- 顺手做个反面实验：flightTask 里塞一段 10ms 的忙循环，观察周期崩坏 → 体会"任务超时"，这就是以后算力预算的依据

### 实验 8-3：临界区与竞态

两个任务共享 `uint16_t shared`：任务 A 写 `shared = 计数`（分高低两次写一半），任务 B 读并打印。
不加保护时迟早读到"半新半旧"的值；用 `taskENTER_CRITICAL()/EXIT` 包住读写后消失。
→ 结论记牢：**临界区保护的是"读-改-写"或"多字节一致性"**，参考代码包住 SPI 收发、MPU 读 14 字节就是这个原因。

### 实验 8-2b：没有示波器怎么测 4ms 抖动（DWT 周期计数器，PC 串口看结果）

示波器/逻辑分析仪很多同学没有——用 Cortex-M3 自带的 **DWT 周期计数器**（72MHz，分辨率 14ns）在软件里量，精度远超要求：

```c
/* 初始化（main 里调用一次） */
CoreDebug->DEMCR |= CoreDebug_DEMCR_TRCENA_Msk;
DWT->CTRL |= DWT_CTRL_CYCCNTENA_Msk;
DWT->CYCCNT = 0;

/* flightTask 里：每轮记录周期并统计抖动 */
uint32_t last = DWT->CYCCNT;
uint32_t maxDev = 0, minDev = 0xFFFFFFFF, n = 0;
while (1) {
    osDelayUntil(pre += 4);                // 4ms 心跳（V2 传绝对 tick）
    uint32_t now = DWT->CYCCNT;
    uint32_t dt_us = (now - last) / 72;    // 72 cycles = 1us
    last = now;
    uint32_t dev = (dt_us > 4000) ? dt_us - 4000 : 4000 - dt_us;  // 偏差(us)
    if (dev > maxDev) maxDev = dev;
    if (dev < minDev) minDev = dev;
    if (++n % 100 == 0)                    // 每 100 轮打印一次，别刷屏
        printf("cycle=%lu us, maxdev=%lu us\r\n", dt_us, maxDev);
}
```

- ✅ 通过标准：`maxdev` ≤ **500us**（±0.5ms），且 100 轮内不漂
- 技巧：`printf` 本身耗时会污染测量，只在 `n%100` 时打印；测完把统计逻辑删掉，别留在正式工程里
- 反面实验：往任务里塞 10ms 忙循环，`maxdev` 立刻爆到数千 us——**这就是"任务超时"的量化证据**

### 实验 8-4：栈与堆监控

CubeMX 里配 FreeRTOS（**Interface=CMSIS_V2**），生成后核对 `FreeRTOSConfig.h`：

| 参数 | 值 | 意义 |
|---|---|---|
| `configTICK_RATE_HZ` | **1000** | 1 tick = 1ms（4ms 周期正好 4 个 tick） |
| `configTOTAL_HEAP_SIZE` | **12*1024** | 堆 12KB：任务的栈/TCB 都从这里分 |
| `configMAX_PRIORITIES` | 32 | 优先级档数（CMSIS 会把 osPriority 映射进来） |
| `configMINIMAL_STACK_SIZE` | 128（字） | 空闲任务栈 |
| `configUSE_PREEMPTION` | 1 | 抢占式调度（必须） |

每个任务打印 `uxTaskGetStackHighWaterMark(NULL)`（剩余最小栈，单位字），留量 <30% 就加栈。

## 3. 验：验收清单（参考项目指标）

- [ ] 三任务并行跑稳，flightTask 周期 4ms ±0.5ms
- [ ] 反面实验：任务超时能复现并解释
- [ ] 竞态实验：无保护出错、有保护正确（能截到一次错误现象最好）
- [ ] 所有任务栈余量 >30%，堆无泄漏（反复创建删除任务测）
- [ ] CPU 占用 <60%（示波器估算法：各任务忙时占比相加）

## 4. 排错

| 现象 | 原因 | 解决 |
|---|---|---|
| 某任务不跑 | 栈溢出/堆不够（configTOTAL_HEAP_SIZE） | 加堆、加大该任务栈 |
| 周期漂移 | 用了 `osDelay` 而非 `osDelayUntil` | 改回固定周期写法 |
| 优先级低的任务饿死 | 高优先级任务不让出 CPU | 检查是否忘了延时/死循环里阻塞 |
| printf 卡顿 | printf 慢 + 临界区里打印 | 打印移出临界区、降频 |
| 周期性毛刺 | 中断/临界区过长 | 缩短临界区，SPI 收发改 DMA（进阶） |

## 5. 课后思考

1. flightTask 和 communicationTask 同为优先级 8——如果通信任务偶尔要 5ms 才做完，会拖累飞控心跳吗？（同优先级轮流执行的意义）
2. 为什么 LED 任务优先级最低，却周期最长？如果反过来把 ledTask 设为最高优先级会出什么事？
3. 参考代码在 `taskENTER_CRITICAL` 里做 SPI 收发（约几十微秒）。临界区里如果放一个 `HAL_Delay(1)` 会发生什么？

**参考答案**

1. 会。同级轮转：通信任务占 5ms 就挤掉了飞控的时间窗口，4ms 心跳被拉长/抖动；稳妥做法是通信任务保持短小非阻塞，或把通信优先级设低一档（如 7 vs 8）。
2. LED 不影响安全、最不重要 → 给最低优先级、最长周期，把 CPU 让给飞控/通信。若设成最高优先级：它每 50ms 就抢占一次，打断飞控与通信，造成周期抖动甚至失控——优先级必须按"实时性/后果"分配，不能按"想让它准时"分配。
3. 临界区关了中断，`HAL_Delay` 依赖 SysTick 更新 tick → tick 不涨 → 死等 → **系统卡死**。结论：临界区里绝不做阻塞操作。

---

*下课预告：第 9 课姿态解算 —— 从"一堆传感器数字"到"飞机现在歪了多少度"。*
