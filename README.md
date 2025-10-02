# 🚗 Balance Car (基于 STM32 的双轮自平衡小车)

![Platform](https://img.shields.io/badge/Platform-STM32-blue?style=flat-square&logo=STMicroelectronics)
![Tool](https://img.shields.io/badge/Tool-MDK--ARM-green?style=flat-square&logo=arm)
![CubeMX](https://img.shields.io/badge/STM32CubeMX-✔-orange?style=flat-square&logo=stmicroelectronics)

## 📖 项目简介
本项目基于 **STM32F103C8T6** 单片机，结合 **MPU6050 姿态传感器**、**PID 控制算法**、**TB6612 电机驱动模块** 等，实现了双轮自平衡小车的设计。  
系统具备 **自平衡控制、蓝牙遥控、自动避障** 三大功能，可作为嵌入式开发、传感器应用与控制算法学习的综合性案例。  

---

## 🔧 系统功能
- **自平衡控制**：MPU6050 姿态检测 + PID 控制电机  
- **避障模式**：HC-SR04 超声波模块检测障碍物并自动规避  
- **蓝牙遥控**：JDY-31 蓝牙模块 + 手机 APP 控制  
- **OLED 显示**：实时显示姿态、状态、电量等信息  

---

## 🛠️ 硬件组成
| 模块              | 功能说明                 |
|-------------------|--------------------------|
| STM32F103C8T6     | 主控芯片，ARM Cortex-M3 |
| MPU6050           | 六轴姿态传感器          |
| HC-SR04           | 超声波测距模块          |
| TB6612FNG         | 电机驱动模块            |
| JGB37-520         | 编码电机（带测速）      |
| JDY-31            | 蓝牙通信模块            |
| OLED 0.96"        | 信息显示                |
| TPS5450 / AMS1117 | 电源管理芯片            |

---

## ⚙️ 软件设计
- **传感器数据采集**：I2C 获取 MPU6050 姿态数据，超声波捕获距离  
- **PID 控制算法**：
  - 直立环：保持车体平衡  
  - 速度环：稳定小车运动速度  
  - 转向环：实现方向控制  
- **蓝牙通信**：串口中断方式收发数据，实现手机 APP 遥控  
- **OLED 显示**：I2C 实时显示工作模式和姿态数据

---
