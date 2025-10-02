# 🚗 Balance Car (基于 STM32 的自平衡车)

![Platform](https://img.shields.io/badge/Platform-STM32-blue?style=flat-square&logo=STMicroelectronics)
![Tool](https://img.shields.io/badge/Tool-MDK--ARM-green?style=flat-square&logo=keil)
![Tool](https://img.shields.io/badge/STM32CubeMX-✔-orange?style=flat-square&logo=STM32)

## 📌 项目简介
本项目实现了一个基于 **STM32F407VET6** 的双轮自平衡车。  
通过 **MPU6050** 采集姿态信息，结合 **PID 控制算法** 实现车辆的自平衡和运动控制。  

## 🔧 功能特性
- 姿态检测：使用 MPU6050（加速度计 + 陀螺仪）  
- 控制算法：PID 控制保持车体平衡  
- 电机驱动：PWM 控制直流电机  
- 可扩展：支持遥控、路径规划等功能扩展  

## 🛠️ 环境依赖
- **硬件**  
  - STM32F407VET6 开发板  
  - MPU6050 传感器  
  - L298N / TB6612 电机驱动模块  
  - 两个直流电机 + 车轮  

- **软件**  
  - [STM32CubeMX](https://www.st.com/en/development-tools/stm32cubemx.html)  
  - [CLion](https://www.jetbrains.com/clion/) 
  - [MDK-ARM (Keil)](https://www.keil.com/)  
  
