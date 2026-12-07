# 第 2 课 · 指针订正 + FreeRTOS 基础实验

> 前置：第 1 课双任务点灯过关、指针 3 小题已做（哪怕全写"不懂"也行）。
> 目标：① 把指针真正讲透到能读驱动代码的程度；② 亲手观察 FreeRTOS 的任务参数、优先级抢占、周期调度三大机制。

---

## 第一部分 · 指针订正（15 分钟讲透）

### 核心就三句话

1. **变量住在内存里，每个房间有门牌号（地址）**。`&x` = 取 x 的门牌号。
2. **指针就是"存门牌号的变量"**。`int16_t *p = &x;` 之后，`*p` = 按门牌号找到房间里的值。
3. **`->` 是"按指针找结构体里的成员"**：`g->x` 等价于 `(*g).x`。

### 对照练习 1 的三道题，记住三个套路

| 套路 | 题号 | 以后在哪见过 |
|---|---|---|
| 结构体指针传参（改外部数据、省复制） | 题 1 | 所有 `Inf_MPU6050_ReadGyroAccel(GyroAccel_Struct *)` 这类驱动函数 |
| 数组名当指针传（缓冲区） | 题 2 | 所有 `HAL_I2C_Mem_Read(..., buf, len, ...)` |
| 字节拼 16 位数（`<<8 \|`） | 题 3 | 所有传感器读数、无线帧解析 |

### 检验一下听没听懂（口头问答）

- `setX(&myGyro)` 改成 `setX(myGyro)` 编译器会报什么错？为什么？
- `JoyStick.THR = (RX_BUFF[4]<<8)|RX_BUFF[5];` 这一行每个符号在干什么？（这是 2.4G 帧解析代码，就是题 3 的活用）

---

## 第二部分 · FreeRTOS 基础实验

### 实验 2-1：任务参数 —— 一个函数点两种灯（练指针）

**讲**：`osThreadNew(ledTask, arg, &attr)` 的第二个参数 `arg` 会原样传给任务的 `void *arg`。传一个**结构体指针**，同一个函数就能干不同的活。

**做**：CubeMX 配 PA1、PA2 两个 GPIO 输出，写：

```c
typedef struct {
    GPIO_TypeDef *port;   // 引脚端口（指针！）
    uint16_t      pin;    // 引脚号
    uint32_t      period; // 闪烁周期 ms
} LedParam;

void ledTask(void *arg)
{
    LedParam *p = (LedParam *)arg;   // 把 void* 转回原类型（读代码要点！）
    while (1) {
        HAL_GPIO_TogglePin(p->port, p->pin);
        osDelay(p->period);
    }
}

/* 放进 freertos.c 的 MX_FREERTOS_Init() 的 USER CODE BEGIN RTOS_THREADS 区 */
static LedParam ledA = {GPIOA, GPIO_PIN_1, 200};
static LedParam ledB = {GPIOA, GPIO_PIN_2, 500};

osThreadNew(ledTask, &ledA, NULL);   // 同一个函数，两种行为
osThreadNew(ledTask, &ledB, NULL);
/* ⚠️ 不能写在 main 的 USER CODE 2——那时内核还没初始化，创建会失败、任务不跑（第 1 课已踩过） */
```

**验**：PA1 快闪、PA2 慢闪，一个函数实现两种灯。
**排错**：`arg` 传的必须是**一直存在的地址**（`static` 或全局），不能是任务里新建的临时变量——悬空指针是 C 最大的坑。

### 实验 2-2：优先级抢占 —— 看见"抢 CPU"

**讲**：高优先级任务就绪时立刻抢占低优先级。数字在 CMSIS-RTOS2 里是 `osPriorityNormal=24`、`osPriorityHigh=48` 这样（越大越高，别跟"数字小优先级高"的 FreeRTOS 原生说法搞混，CubeMX 封装后按 CMSIS 来）。

**做**：PA1 给"忙碌的高优先级任务"，PA2 给"无辜的低优先级任务"：

**先纠正一个我自己写错的点**：不能用 `osDelay` 模拟"霸占 CPU"——`osDelay` 是**阻塞延时，会把 CPU 让出去**，低优先级任务照样跑，实验现象根本出不来。真正"占着 CPU 不让"的是**忙等（busy-wait）循环**：

```c
/* 忙等 ms 毫秒：期间死转，不让出 CPU */
#define BUSY_LOOP 200000          /* ⚠️ 需要标定：调到每次约 20ms，见下方说明 */
static void busy_ms(uint32_t ms)
{
    for (uint32_t k = 0; k < ms; k++)
        for (volatile uint32_t i = 0; i < BUSY_LOOP; i++) { __NOP(); }
}

void busyHighTask(void *arg)     // 高优先级：每 100ms 醒来，霸占 CPU 20ms
{
    while (1) {
        osDelay(100);                          // 睡 100ms（让出）
        HAL_GPIO_WritePin(GPIOA, GPIO_PIN_1, GPIO_PIN_SET);
        busy_ms(20);                           // 占着 CPU 死转 20ms（不让出）
        HAL_GPIO_WritePin(GPIOA, GPIO_PIN_1, GPIO_PIN_RESET);
    }
}

void blinkLowTask(void *arg)     // 低优先级：老实闪灯
{
    while (1) {
        HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_2);
        osDelay(50);
    }
}
```

> **"睡"与"占"的区别（本实验的核心）**：
> - `osDelay(20)` = 我睡 20ms，CPU 给别人 → 低优先级灯不受影响
> - `busy_ms(20)` = 我转 20ms，CPU 被我占着 → 低优先级灯被冻住
>
> **报错速查**：① `busy_ms` 未声明 → 把函数定义放在 `busyHighTask` **前面**，或在文件顶部加原型 `static void busy_ms(uint32_t ms);`
> ② `__NOP` 未定义 → `main.h` 一般自带 core 头；仍报就把 `__NOP();` 换成空语句 `;`（`volatile` 已保证循环不被优化）
> ③ "expected declaration" → 把函数塞进另一个函数里了，挪到文件作用域
>
> **标定 BUSY_LOOP**：先随便填 200000，下载后看 PA1 亮的时间大约多长，按比例调（太长减半、太短加倍），调到亮约 20ms 即可（目测/秒表/示波器都行）。`volatile` 不能删，否则编译器会把空循环优化掉。

> **⚠️ 更稳的做法（推荐，不用标定）**：用 DWT 周期计数器精确忙等，按 CPU 频率自动算，不会"一忙好几秒"：
> ```c
> static void busy_ms(uint32_t ms)
> {
>     uint32_t start  = DWT->CYCCNT;
>     uint32_t cycles = ms * (SystemCoreClock / 1000U);   // 每秒周期数/1000
>     while ((DWT->CYCCNT - start) < cycles) { __NOP(); }
> }
> /* 并在 osKernelInitialize() 之前初始化一次： */
> CoreDebug->DEMCR |= CoreDebug_DEMCR_TRCENA_Msk;
> DWT->CTRL |= DWT_CTRL_CYCCNTENA_Msk;
> DWT->CYCCNT = 0;
> ```
> 若时钟还是 HSI 8MHz，`SystemCoreClock` 会自动是 8000000，同样算得准。

创建时指定优先级（第三个参数传属性结构体）：

```c
const osThreadAttr_t hiAttr = { .name = "hi", .stack_size = 128*4, .priority = osPriorityHigh };
const osThreadAttr_t loAttr = { .name = "lo", .stack_size = 128*4, .priority = osPriorityBelowNormal };
osThreadNew(busyHighTask,  NULL, &hiAttr);
osThreadNew(blinkLowTask,  NULL, &loAttr);
/* 同样必须放在 freertos.c 的 MX_FREERTOS_Init() 里，不能放 main 的 USER CODE 2 */
```

**验**：PA2 的灯闪得**不均匀**（每 100ms 被卡 20ms）；把两个优先级对调，现象反过来——亲眼看到"抢占"。
**排错**：
- 毫无影响 → 先确认 `busy_ms()` 真的在占 CPU：把 BUSY_LOOP 调大 10 倍，若 PA1 亮的时间明显变长、PA2 被卡更久，说明忙等生效；再查 `.priority` 是否真传进去了（拼错会静默用默认值）
- PA1 根本不亮 → `busy_ms` 的死循环被编译器优化掉了（`volatile` 漏了）

### 实验 2-3：周期调度 —— `osDelayUntil` 才是飞控的心跳

**讲**：飞控任务要求严格 4ms 一次。`osDelay(4)` 是"睡 4ms 再算"，算的时间会累加漂移；`osDelayUntil` 是"固定节拍醒来"。参考项目的 `vTaskDelayUntil` 就是它。

**做**：一个任务用 `osDelay`、一个用 `osDelayUntil`，都 200ms 翻转一次 PA1/PA2，用示波器（或 ST-Link 的逻辑分析仪功能、再不然肉眼对比）观察：

```c
void stableTask(void *arg)
{
    uint32_t tick = osKernelGetTickCount();   // 起始绝对时刻
    while (1) {
        HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_2);
        tick += 200;                          // 下一次唤醒的绝对时刻
        osDelayUntil(tick);                   // ⚠️ V2 只传一个参数：绝对 tick
    }
}
```

> **三个版本的函数签名（报错常客）**：
> | API | 写法 | 传入 |
> |---|---|---|
> | CMSIS-RTOS **V1** | `osDelayUntil(&tick, 200)` | 上次唤醒时刻**指针** + 相对 ms |
> | CMSIS-RTOS **V2** | `osDelayUntil(tick)` | **绝对 tick**（自己 `tick += 200`） |
> | FreeRTOS 原生 | `vTaskDelayUntil(&last, 200)` | 上次唤醒时刻指针 + 相对 tick |
>
> 你项目是 V2，所以 `&tick, 200` 会报 `#167 类型不匹配` + `#140 参数过多`。

**验**：`osDelayUntil` 的翻转周期稳定；把任务里故意加一段耗时循环（模拟"算得慢"），`osDelay` 版周期变长，`osDelayUntil` 版不变。
**排错**：`osDelayUntil` 的 tick 变量要放在循环外初始化（否则每次从当前时刻算，就退化成 osDelay 了）。

---

## 验收清单（向老师汇报用）

- [ ] 实验 2-1：一个任务函数点出两种频率的灯
- [ ] 实验 2-2：观察到优先级抢占现象，并能口头解释为什么
- [ ] 实验 2-3：说得出 `osDelay` 和 `osDelayUntil` 的区别（一句话）
- [ ] 口头问答 2 题能答上（或提出不明白的点）

## 课后思考

1. 参考项目里 `taskENTER_CRITICAL(); ... taskEXIT_CRITICAL();` 包住收发数据是为什么？（提示：跟实验 2-2 的抢占有什么关系？）
2. 飞控任务 4ms 周期、通信任务 6ms 周期，谁的优先级应该更高？为什么？
