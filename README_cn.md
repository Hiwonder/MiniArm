# MiniArm

[English](README.md) | 中文

## 产品概述

### 关于 MiniArm

对于希望在不受复杂软件栈束缚的情况下进入机器人世界的创客和爱好者来说，MiniArm 提供了最直接的路径：拿起硬件，写几行 Arduino 代码，看着一个真实的机械臂响应你的指令。不需要 ROS，不需要 Linux，没有陡峭的学习曲线——只有你、你的创意和一个能力出众的机械臂。

幻尔 MiniArm 是一款以 Arduino UNO 开发板为核心的紧凑型开源机械臂。采用 7.4V 锂电池供电，实现无线自由移动；随附 6 路旋钮扩展板和无线蓝牙模块，开箱即可通过旋钮或手机 App 开始控制。预留的 IO 接口与 IIC 接口，配合传感器拓展包，构建起一个不断扩展的创意项目生态系统——从超声波控制夹爪到搭载 ESP32-Cam 的计算机视觉，应有尽有。

MiniArm 只做一件事：给你一个真实的、可编程的、与你一同成长的机械臂。

### 核心：简洁硬件，无限项目

MiniArm 的硬件设计在易用性与可扩展性之间取得了完美平衡。

**Arduino UNO 核心**：整套控制系统运行于广泛普及的 Arduino UNO，意味着完整的 Arduino 生态——库、社区支持、IDE——触手可及，无需任何专有 SDK。

**三种开箱即用控制模式**：出厂固件支持三种可无缝切换的控制模式：
- **旋钮模式**：六个模拟旋钮直接映射到六个舵机关节，实现直观的触觉控制。
- **App 模式**：通过蓝牙连接，用幻尔手机 App 实时控制机械臂，每个关节均配有角度滑动条。
- **动作组模式**：录制并回放存储在板载 EEPROM 中的动作序列（最多 80 个动作），实现可重复的自动化工作流程。

**7.4V 锂电池供电**：板载电池供电彻底摆脱桌面束缚，机械臂无需电源插座即可自由运行，非常适合演示、课堂教学和便携式项目。

**IO & IIC 传感器扩展**：专用扩展引脚提供 GPIO 和 I²C 外设的即时接入。搭配传感器拓展包，即可解锁触摸控制、超声波测距、IMU 姿态控制等更多功能——无需额外接线。

### 软件栈：原生 Arduino，完全开源

MiniArm 仓库中的每一个例程均以标准 Arduino C++ 编写，完全开源，代码易读、易改、易扩展。

**丰富的传感器应用例程**：项目随附一系列开箱即用的传感器应用例程：

- **触摸传感器控制** (`MiniArm_touch`)：触摸传感器检测到触摸，机械臂夹取物块；再次触摸，将物块放置到左侧——不到 30 行任务代码，完整的搬运流程。
- **超声波测距** (`MiniArm_Ultrasound`)：夹爪开合角度持续映射到超声波传感器的测距值——距离越远越张开，距离越近越闭合。
- **声波夹取** (`MiniArm_Ultrasound_Grab`)：将超声波测距与完整的搬运动作组相结合——检测到物体进入范围后，自动夹取并移至一侧。
- **IMU 姿态控制** (`MiniArm_IMU`)：通过 I²C 读取 MPU6050 六轴陀螺仪/加速度计，机械臂的姿态实时跟随传感器的倾斜角度变化。
- **颜色追踪** (`MiniArm_color_trace` + `ESP32Cam_color_trace`)：ESP32-Cam 模块运行颜色识别算法，通过 I²C 将目标位置发送给 UNO，机械臂持续追踪并跟随检测到的颜色目标。
- **颜色分拣** (`MiniArm_color_clamp` + `ESP32Cam_color_clamp`)：通过 ESP32-Cam 检测蓝色和绿色物体，将其分拣至两侧——在 Arduino + ESP32-Cam 的组合上实现完整的计算机视觉分拣流水线。
- **人脸识别打招呼** (`MiniArm_face_hello` + `ESP32Cam_face_detect_bin`)：ESP32-Cam 检测到人脸后，通过 I²C 通知 UNO，机械臂夹爪开合做出挥手致意动作。

**动作组系统**：动作以紧凑格式存储在 EEPROM（每个动作 6 字节，最多 80 步），可通过 App 录制自定义动作序列，并自主回放。

**RGB LED + 蜂鸣器反馈**：所有例程均通过 WS2812 RGB LED 和蜂鸣器提供清晰的视觉与音频状态反馈，让您一眼掌握机械臂当前状态。

### 可扩展性与学习：你的机器人实验台

MiniArm 是起点，而非终点。

**简易动作控制** (`mini_action` / `mini_actions_group`)：这些精简例程演示了如何在代码中定义单个动作和完整动作组序列，是任何自定义应用的基础构建模块。

**读取动作数据** (`read_mini` / `read_mini_actions`)：配套例程通过串口回读 EEPROM 中存储的动作数据，帮助你检查和调试录制的动作序列。

**ESP32-Cam 视觉流水线**：随附的 ESP32-Cam 例程（`ESP32Cam_color_clamp`、`ESP32Cam_color_trace`、`ESP32Cam_face_detect_bin`）使用 LAB 色彩空间分割算法和专用人脸检测固件，在设备端完整实现计算机视觉。UNO 与 ESP32-Cam 通过 I²C 简洁通信，将视觉层与运动层清晰分离。

**结构化学习路径**：每个例程自成体系，循序渐进地引入新的硬件和软件概念——从基础舵机控制到传感器集成，再到计算机视觉——使 MiniArm 成为系统性机器人教育的优质平台。

## 仓库结构

```
MiniArm/
├── MiniArm_factory/            # 出厂默认固件：旋钮 / App / 动作组三模式控制
├── MiniArm_touch/              # 触摸传感器控制：触摸夹取，再次触摸放置
├── MiniArm_Ultrasound/         # 超声波测距：夹爪开合角度映射到距离值
├── MiniArm_Ultrasound_Grab/    # 声波夹取：检测物体后自动夹取并移至一侧
├── MiniArm_IMU/                # IMU 姿态控制：机械臂姿态实时跟随 MPU6050 倾角
├── MiniArm_color_trace/        # 颜色追踪（UNO 端）：跟随 ESP32-Cam 颜色检测结果
├── MiniArm_color_clamp/        # 颜色分拣（UNO 端）：将蓝色/绿色物体分拣至两侧
├── MiniArm_face_hello/         # 人脸打招呼（UNO 端）：检测到人脸时挥爪致意
├── ESP32Cam_color_trace/       # 颜色追踪（ESP32-Cam 端）：LAB 色彩空间颜色检测
├── ESP32Cam_color_clamp/       # 颜色分拣（ESP32-Cam 端）：多色分类识别
├── ESP32Cam_face_detect_bin/   # 人脸检测固件二进制文件（用于 ESP32-Cam 烧录）
├── mini_action/                # 基础单动作控制示例
├── mini_actions_group/         # 动作组序列控制示例
├── read_mini/                  # 通过串口回读 EEPROM 中的单动作数据
└── read_mini_actions/          # 通过串口回读 EEPROM 中的动作组数据
```

## 官方资源

### 幻尔科技官方

- **官方网站**: [https://www.hiwonder.com/](https://www.hiwonder.com/)
- **产品页面**: [https://www.hiwonder.com/products/miniarm](https://www.hiwonder.com/products/miniarm)
- **官方文档**: [https://docs.hiwonder.com/projects/MiniArm/en/latest/](https://docs.hiwonder.com/projects/MiniArm/en/latest/)
- **技术支持**: support@hiwonder.com

## 快速开始

### 安装

请参考[官方文档](https://docs.hiwonder.com/projects/MiniArm/en/latest/)获取针对您硬件平台的详细安装说明。

## 社区与支持

- **GitHub Issues**: 报告问题和请求功能
- **邮件支持**: support@hiwonder.com
- **文档资料**: 全面的指南和教程

## 许可证

本项目开源，可用于教育和研究目的。

---

**幻尔科技** - 赋能机器人教育创新
