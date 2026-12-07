# PC 端算法验证环境（A6 阶段工具，学期中吃下核心算法的关键）

> 目的：把**滤波、四元数姿态解算、串级 PID、定高融合**写成纯 C，在电脑上用测试向量验证对错——
> 不等硬件、不烧板子，寒假上机时代码**原样搬进飞控**。本方案 30 分钟搭好。

## 1. 安装 gcc（Windows，一次搞定）

1. 下载 **w64devkit**（解压即用的 gcc 套件，绿色免安装；或用 MSYS2/TDM-GCC 也行）
2. 解压到如 `C:\w64devkit`，把 `C:\w64devkit\bin` 加进系统 PATH
3. 验证：新开终端 `gcc --version` 有版本号即可

> 你有 VSCode：装 "C/C++" 扩展即可获得语法高亮与调试；编译直接用终端里的 gcc 命令，**先不上 CMake**，保持简单。

## 2. 目录结构（建在 my_quad 里）

```
my_quad/pc_sim/
├── build.bat          # 一键编译运行
├── test_main.c        # 测试主程序（用例在这写）
├── common.h           # 结构体定义（从 Com_Config.h 拷需要的）
├── Com_Filter.c/.h    # 从 Common/util/ 拷（几乎纯 C）
├── Com_imu.c/.h       # 从 Common/imu/ 拷
└── Com_PID.c/.h       # 从 Common/pid/ 拷
```

**移植三原则**：
1. 算法文件本来就基本纯 C（只依赖 `math.h`/`stdint.h`），拷过来就能编
2. 删掉对 HAL/FreeRTOS 的 include，把用到的结构体（`GyroAccel_Struct` 等）拷进 `common.h`
3. **Q_rsqrt 里的 `long` 要改成 `int32_t`**（PC 的 64 位 Linux 上 `long` 是 64 位会算错；Windows gcc 是 32 位没事，但统一改了最稳）

## 3. build.bat（一键跑）

```bat
gcc -O2 -o sim.exe test_main.c Com_Filter.c Com_imu.c Com_PID.c -lm
sim.exe
```

（`-lm` 链接数学库——`asin/atan2` 必须；不加会报 undefined reference）

## 4. 测试用例表（A6 的验收就看这个）

| # | 模块 | 输入 | 期望 |
|---|---|---|---|
| 1 | 姿态解算 | 静止水平：accel=(0,0,16384)，gyro=(0,0,0)，跑 500 步 | pitch/roll ≈ 0°，无 NaN |
| 2 | 姿态解算 | 前倾 45° 静止：accel=(0,11585,11585) | pitch ≈ ±45°（符号按你的轴定义核对） |
| 3 | 姿态解算 | yaw：gyroZ=1638（≈100°/s）跑 1 秒 | yaw ≈ ±100° |
| 4 | 姿态解算 | 乱晃 100 步随机数据后归于水平 | 3 秒内收敛回 0±1° |
| 5 | 滤波 | 阶跃 0→1000 进低通 | 单调爬升趋近 1000，不过冲 |
| 6 | PID | 二阶对象（弹簧-阻尼仿真）+ 阶跃期望 | 收敛、无持续振荡；Kp 加大出现振荡 |
| 7 | 混控 | 给定 THR/Roll/Pitch/Yaw 与 PID 输出 | 四电机值符合混控公式、限幅 0~1000 |
| 8 | 定高融合 | 高度序列含 8190 跳变 / 斜面异常值 | 异常被剔除、速度估计合理 |

## 5. test_main.c 骨架（用例往里加）

```c
#include <stdio.h>
#include "common.h"
#include "Com_IMU.h"

int main(void)
{
    GyroAccel_Struct ga = {0};
    EulerAngle_Struct ea = {0};
    ga.Accel.AccelZ = 16384;            // 用例1：静止水平
    for (int i = 0; i < 500; i++)
        Common_IMU_GetEulerAngle(&ga, &ea, 0.004f);
    printf("pitch=%.2f roll=%.2f %s\n", ea.pitch, ea.roll,
           (ea.pitch < 1.0f && ea.pitch > -1.0f) ? "PASS" : "FAIL");
    return 0;
}
```

## 6. 常见坑

| 现象 | 解法 |
|---|---|
| `undefined reference to asin/atan2` | 编译加 `-lm` |
| 控制台中文乱码 | 运行 `chcp 65001` 或输出用英文 |
| 结果和板子上不一样 | 单位检查：解算内部弧度、输出角度（`RtA`），测试向量别混 |
| `int16` 溢出怪数据 | 测试向量别超 ±32767 |

## 7. 驱动代码 PC 单测（A4 传感器代码模式用，没硬件也能证明代码对）

思路：**mock 一个假 HAL**——`hal_mock.c` 里实现 `HAL_I2C_Mem_Write/Read`，内部维护一个"虚拟寄存器数组 + 调用日志"，你的驱动代码原样编译进来，测试用例检查它"该写的寄存器写对了、该读的数据解析对了"。

```c
/* hal_mock.c —— 虚拟的 MPU6050 */
#include <stdint.h>
#include <string.h>
uint8_t mock_regs[256];          // 虚拟寄存器
uint8_t last_write_reg, last_write_val;   // 调用日志

int HAL_I2C_Mem_Write(int bus, int dev, int reg, int mode, uint8_t *data, int len, int t)
{
    memcpy(&mock_regs[reg], data, len);    // 写=放进虚拟寄存器
    return 0;
}
int HAL_I2C_Mem_Read(int bus, int dev, int reg, int mode, uint8_t *data, int len, int t)
{
    memcpy(data, &mock_regs[reg], len);    // 读=从虚拟寄存器取
    return 0;
}
```

**A4 的三个单测用例**（照这个格式写）：

| # | 测什么 | 怎么造数据 | 期望 |
|---|---|---|---|
| D1 | 初始化序列 | 跑 `Inf_MPU6050_Init()` 后查 `mock_regs` | 0x6B=0x01（唤醒+时钟源）、0x1B=3<<3、0x19=1……逐条对得上参考 |
| D2 | 数据解析 | 往 `mock_regs[0x3B..]` 塞 `0xFF,0x9C,...` 再调读数函数 | 结构体里是 **-100** 而不是 65436（`int16` 强转对） |
| D3 | 校准逻辑 | 连续喂"静止"数据调 `Calibrate` | 零偏=喂入值均值；喂"抖动"数据时一直等待 |

> 好处：B 阶段上机前，你的驱动已经被"虚拟器件"测过一遍；上机只查接线和时序这类硬件问题。
> 编译时把 `hal_mock.c` 放进工程、**不链接真实 HAL**——`build.bat` 里加进去即可。

## 8. 用例 6 的被控对象模型（二阶弹簧-阻尼，PID 闭环仿真用）

```c
/* 最小"姿态动力学"替身：力 → 位置（弹簧拉回 + 阻尼衰减） */
typedef struct { double pos, vel; } Plant;

double plant_step(Plant *p, double force, double dt,
                  double mass, double k_spring, double damp)
{
    double acc = (force - k_spring * p->pos - damp * p->vel) / mass;
    p->vel += acc * dt;
    p->pos += p->vel * dt;
    return p->pos;              // 返回"测量值"
}
```

**闭环测试流程**（每 4ms 一步，模拟飞控周期）：

```
期望 setpoint=1.0 ──► [你的串级/单环 PID] ──► force ──► [plant_step] ──► pos（测量值）──┘
```

断言三条：① 500 步内 `|setpoint - pos| < 0.05`（收敛）；② 途中无来回振荡（过冲 <1 次）；
③ 把 `kp` ×5 再跑 → **应复现持续振荡**（证明你的 PID 真在闭环里起作用）。
