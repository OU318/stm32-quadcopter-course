# 第 4 课 · 外设打底 ②：I2C + SPI + ADC+DMA

> 前置：第 3 课验收过关。本课三个总线对应飞行器三类关键器件：
> I2C → MPU6050/VL53L1X；SPI → SI24R1 无线；ADC+DMA → 摇杆/电池电压。
> 除 I2C 扫描需要等模块到货才能"扫到东西"，SPI 回环、ADC 验证**今天就能做**。

---

## 第一部分 · I2C：两根线挂一串器件

### 1. 讲：只要懂 5 件事

1. **两根线**：SCL（时钟，主机产生）、SDA（数据，双向）
2. **器件地址**：每个从机有 7 位地址（MPU6050=`0x68`，VL53L1X=`0x29`）；HAL 传参要 `addr<<1`（最低位留给读写方向）
3. **读写本质**：写 = 发"地址+寄存器号+数据"；读 = 发"地址+寄存器号"再收数据（`HAL_I2C_Mem_Read` 一步做完）
4. **应答（ACK）**：从机收到地址拉低 SDA 一声"我在"——**扫描器就是靠这个找设备**
5. **挂死**：从机干活干一半被复位，SCL 被拉低死锁 → 处理办法：时钟线上手动发 9 个脉冲救活（记下来，将来 2.4G/传感器"突然失联"用得上）

### 2. 做：实验 4-1 I2C 扫描器（到货即插即用）

打 CubeMX 里配 I2C1（逐项）：

| 参数 | 设置值 | 说明 |
|---|---|---|
| Mode | **I2C** | |
| I2C Speed Mode | **Standard Mode**（100kHz） | 熟练后可 Fast 400kHz |
| Clock Speed | 100000 | |
| Dual Address Mode | Disable | 单地址 |
| 引脚 | **PB6 = SCL、PB7 = SDA** | |
| 上拉 | 模块自带 4.7k，不用外接 | 杜邦线 <20cm |

写一个扫描函数，把整条总线扫一遍：

```c
void i2c_scan(void)
{
    printf("scan i2c...\r\n");
    for (uint8_t addr = 0x08; addr < 0x78; addr++) {          // 7 位地址合法范围
        if (HAL_I2C_IsDeviceReady(&hi2c1, addr << 1, 1, 10) == HAL_OK)
            printf("found device: 0x%02X\r\n", addr);
    }
}
```

没接模块时一行 "found" 都不打印——这本身就是正确现象（说明扫描器在工作、总线上确实没设备）。
**模块到货后**逐个插上再扫：MPU6050 应出 `0x68`（AD0 接高则 `0x69`），VL53L1X 应出 `0x29`。

### 3. 验

- [ ] 空总线：扫描完整跑完、无误报
- [ ]（到货后）插上模块能扫出对应地址
- [ ] 能解释为什么 HAL 传地址要 `<<1`

### 4. 排错

| 现象 | 原因 | 解决 |
|---|---|---|
| 什么也扫不到但接了模块 | SDA/SCL 接反、没共地、缺上拉 | 模块自带上拉即可；查线序 |
| 扫到一堆乱地址 | 接触不良/杜邦线太长 | 换短线 |
| 之前好好的突然全挂 | I2C 挂死 | 教训记好：重新上电，或后面上"9 个时钟脉冲"急救代码 |

---

## 第二部分 · SPI：无线模块的总线

### 1. 讲

- **四根线**：SCK、MOSI（主出）、MISO（主入）、CS（片选，低有效）
- **同步全双工**：每发一个字节的同时收一个字节——发和收是一次动作的两面
- **Mode 0**：空闲时 SCK 低电平，第一个边沿采样（nRF24L01/SI24R1 用的就是 Mode 0）
- **CS 管理**：传输前拉低、传完拉高；SI24R1 还多一根 CE（收发使能），第 7 课见

### 2. 做：实验 4-2 SPI 回环（一根杜邦线，无需模块）✅ 今天就能做

CubeMX 配 SPI1（逐项）：

| 参数 | 设置值 | 说明 |
|---|---|---|
| Mode | **Full-Duplex Master** | 全双工主机 |
| Data Size | 8 Bits | |
| First Bit | MSB First | |
| Clock Polarity / Phase | **Low / 1Edge**（Mode 0） | nRF/SI24R1 必须 Mode 0 |
| Prescaler | **16**（先慢，稳定后改 4） | SPI1 在 APB2，72MHz/16=4.5MHz |
| NSS | **Software** | ⚠️ 别选 Hardware，CS 用 GPIO 手动控 |
| 引脚 | PA5=SCK、PA6=MISO、PA7=MOSI | |

**拿一根杜邦线把 PA7(MOSI) 和 PA6(MISO) 短接**，发什么就该收回什么：

```c
uint8_t tx[4] = {0xA5, 0x5A, 0x12, 0x34};
uint8_t rx[4] = {0};
HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_RESET);   // CS 拉低
HAL_SPI_TransmitReceive(&hspi1, tx, rx, 4, 100);        // 发 4 字节同时收 4 字节
HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_SET);     // CS 拉高

for (int i = 0; i < 4; i++)
    printf("rx[%d]=0x%02X %s\r\n", i, rx[i], (rx[i]==tx[i]) ? "OK" : "ERR");
```

### 3. 验

- [ ] 4 个字节全部 `OK`（收 = 发）
- [ ] 拔掉短接线后全部 `ERR` 或 `0x00`——证明测的确实是这两根线
- [ ] 能一句话说出 MOSI/MISO 各自方向

### 4. 排错

全 `0xFF`/`0x00`：短接线没插好或 CS 时序不对；个别字节错：SPI 时钟太快，把 Prescaler 调大再试。

---

## 第三部分 · ADC + DMA：摇杆数据的搬运方式

### 1. 讲

- **ADC**：模拟电压 → 12 位数字（0~4095，对应 0~3.3V）
- **DMA**：ADC 采完自动把结果搬进内存数组，**不经过 CPU**——CPU 该算 PID 算 PID
- **扫描+连续+循环**：4 个通道轮流采、停不下来、数组满了从头覆盖（参考项目遥控器 `adc.c` 就是这个配置：4 通道、DMA1_CH1、半字、循环模式）

### 2. 做：实验 4-3 双通道采样（杜邦线即可）

CubeMX 配 ADC1（逐项）：

| 参数 | 设置值 | 说明 |
|---|---|---|
| IN0 / IN1 | 勾选 PA0、PA1 | 通道 0、1 |
| Scan Conversion Mode | **Enable** | 多通道轮流采 |
| Continuous Conversion Mode | **Enable** | 连续转换 |
| Number of Conversion | **2** | 本实验 2 通道 |
| External Trigger | Software start | |
| Data Alignment | **Right** | |
| Sampling Time | **55.5 Cycles** | 高阻抗信号更稳 |
| Rank | CH0→Rank1、CH1→Rank2 | 顺序对应数组下标 |
| DMA（DMA Settings） | ADC1 → DMA1_CH1：**Circular、Half Word、Memory Increment** | 循环搬进数组 |

内存里放 `uint16_t adc_val[2];`，启动后循环打印：

```c
HAL_ADC_Start_DMA(&hadc1, (uint32_t *)adc_val, 2);   // 2 个结果自动搬运
while (1) {
    printf("ch0=%4d ch1=%4d\r\n", adc_val[0], adc_val[1]);
    osDelay(300);
}
```

PA0/PA1 分别拿杜邦线接 **3.3V 和 GND**：应看到 `4095 附近 / 0 附近`，对调后反过来。

### 3. 验

- [ ] 数值随接线在 0/4095 间正确变化
- [ ] 手指碰悬空引脚数值会乱跳（体会"悬空输入"现象，将来摇杆信号不稳就知道为什么）
- [ ] 能说出 DMA 在这段代码里干了什么（答：把 ADC 结果自动搬进 `adc_val[]`，CPU 不参与）

### 4. 排错

数值恒为 0：DMA 没启动或 `adc_val` 不是全局/静态数组（局部变量地址会失效——**又是指针知识点**）。

---

## 验收清单（向老师汇报用）

- [ ] 实验 4-1 扫描器代码完成（空总线现象正确；到货后补测）
- [ ] 实验 4-2 SPI 回环 4 字节全 OK
- [ ] 实验 4-3 ADC 端点值验证正确
- [ ] 口答：I2C 和 SPI 各接几根线？哪个器件用哪个？

## 课后思考

1. MPU6050 一帧数据 14 字节、摇杆 4 通道 ADC——一个用 I2C 读、一个用 DMA 搬，为什么都"不想麻烦 CPU"？
2. 如果 SPI 回环 OK 但插上 nRF24L01 却通信失败，你第一步查什么？（第 7 课伏笔）

**参考答案**

1. 因为 CPU 的时间要留给 4ms 飞控循环（读传感器→解算→PID→输出）。I2C/ADC 的"搬运"是纯体力活，用 DMA/硬件搬运可以让 CPU 不参与等待；否则 CPU 阻塞在总线等待上，飞控周期就会被拉长、抖动变大。
2. 第一步查**模块的供电与接线**：VCC 是否 3.3V、是否共地、CE/CS 是否接对、VCC 旁有没有 10µF 电容（nRF 发射瞬间掉电是头号故障）；其次才是地址/信道/速率与对端是否一致。

---

*至此 M2 外设打底教材全部就绪。硬件到货后先重做 4-1（应扫出 0x68/0x29），然后进入第 5 课 MPU6050。*
