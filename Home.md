大家好，欢迎大家一起构建六足甲虫机器人-BeetleBot，在这里我将为你们介绍BeetleBot的搭建、调试过程。

1. 项目简介
BeetleBot是一款基于Arduino和ESP01S模块的开源六足机器人，适用于个人Diy和青少年教育领域。
市场上大部分这种多足仿生机器人都使用了定制PCB，我设计这款机器人就是致力于不使用任何定制开发的PCB，而是完全使用市场可以购买到的开发版、模块和组件。

<img width="492" height="382" alt="微信图片_20260414133030_84_177" src="https://github.com/user-attachments/assets/de9a132b-59ac-4212-ae0d-9a5a840c4f2e" />



2. 机器人介绍
2.1. 机器人主体框架：
机器人身体结构和主体框架通过3D打印完成，3D打印文件可以从MakerWorld中下载，链接如下：
https://makerworld.com.cn/zh/models/1950825-ji-yu-arduinode-liu-zu-ji-qi-ren-beetlebot1-0#profileId-2167572

2.2. 电子元件与模块：
2.2.1. 机器人控制单元：
Arduino Nano + 扩展版

2.2.2. 通信控制：
ESP01S模块，机器人通过这个模块建立的WI-FI AP进行控制

2.2.3. 传感器：
HC-SR04超声波传感器模块：提供避障功能
GY-521 MPU-6050模块模块：三轴陀螺仪传感器，我们使用这个模块开发自稳定功能