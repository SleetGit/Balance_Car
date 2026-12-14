# STM32 双轮自平衡小车

STM32F103C8T6 读取 MPU6050 的姿态数据与左右轮编码器反馈，分别计算直立、速度和转向控制量，再通过 TB6612FNG 驱动两侧电机。小车支持蓝牙遥控和超声波避障。

[控制主程序](user_main/user_main.c) · [PID 实现](pid/pid.c) · [电机驱动](TB6612FNG/motor.c) · [PCB 工程](pcb/Balance_Car.eprj)

## 平衡控制

在 [user_main.c](user_main/user_main.c) 中，从 `HAL_GPIO_EXTI_Callback()` 可以看到传感器反馈如何转换为两路 PWM。

| 控制环 | 输入 | 函数 |
| --- | --- | --- |
| 直立 | 俯仰角、机械平衡角和角速度 | `balance_UP()` |
| 速度 | 左右轮编码器反馈和目标速度 | `velocity_UP()` |
| 转向 | 偏航角速度和目标转向量 | `Turn_UP()` |

两轮共用直立和速度控制量，转向量分别加到左轮、从右轮减去。

```c
Moto1 = Balance_Pwm - Velocity_Pwm + Turn_Pwm;
Moto2 = Balance_Pwm - Velocity_Pwm - Turn_Pwm;
```

## 遥控与避障

JDY-31 通过 USART2 传输单字节指令。串口接收回调将指令交给 `BluetoothCMD()`，对应关系如下。

| 左 | 中 | 右 |
| --- | --- | --- |
| `H` 左前 | `A` 前进 | `B` 右前 |
| `G` 左转 | `Z` 停止 | `C` 右转 |
| `F` 左后 | `E` 后退 | `D` 右后 |

避障模式下，[HC-SR04 驱动](hcsr04/hcsr04.c) 负责测距，`Mode_State()` 根据障碍标志调整目标速度和转向量。OLED 显示当前模式、姿态和电池电压。

## 硬件组成

| 模块 | 用途 |
| --- | --- |
| STM32F103C8T6 | 主控，ARM Cortex-M3 |
| [MPU6050](mpu6050/) | 六轴姿态检测 |
| HC-SR04 | 超声波测距 |
| TB6612FNG 与 JGB37-520 编码电机 | 双轮驱动与测速 |
| JDY-31 | 手机蓝牙遥控 |
| [0.96 英寸 OLED](OLED/) | 状态显示 |
| TPS5450 与 AMS1117 | 电源管理 |

## 构建固件

需要 CMake 3.29 或更高版本，以及 Arm GNU 工具链（`arm-none-eabi-gcc`、`g++` 和 `objcopy` 的交叉编译版本）。在仓库根目录运行以下命令。

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build --parallel
```

单配置生成器会在 `build/` 下生成 `Balance_Car.elf`、`Balance_Car.hex` 和 `Balance_Car.bin`。外设配置见 [Balance_Car.ioc](Balance_Car.ioc)，构建规则见 [CMakeLists.txt](CMakeLists.txt)。

仓库中已有 `cmake-build-debug/`。首次在本机配置时，使用新的 `build/` 目录可避免沿用旧的 CMake 缓存。
