# 嵌入式系统与硬件项目

从 51 单片机的第一组外设实验，到 FPGA 多路视频和 RK3568 车机。这里按硬件平台整理了 14 个公开项目，点击图片进入完整工程。

| **[小紫智驾](https://github.com/Macchiato-7782/rk3568-fpga-adas)** | **[双屏共享终端](https://github.com/Macchiato-7782/AX7010_Shared_Console)** | **[三色墨水屏日历](https://github.com/Macchiato-7782/InkCalendar)** |
|:---:|:---:|:---:|
| [<img src="https://raw.githubusercontent.com/Macchiato-7782/rk3568-fpga-adas/main/docs/images/demo-chassis.jpg" width="280" alt="小紫智驾">](https://github.com/Macchiato-7782/rk3568-fpga-adas) | [<img src="https://raw.githubusercontent.com/Macchiato-7782/AX7010_Shared_Console/main/docs/images/hardware-setup.jpg" width="280" alt="双屏共享终端">](https://github.com/Macchiato-7782/AX7010_Shared_Console) | [<img src="https://raw.githubusercontent.com/Macchiato-7782/InkCalendar/main/docs/images/calendar.png" width="280" alt="三色墨水屏日历">](https://github.com/Macchiato-7782/InkCalendar) |
| RK3568 · PG2L100H | AX7010 · Zynq | ESP32-S3 · E-paper |

[RK3568 + FPGA](#k3568)　·　[AX7010](#ax7010)　·　[STM32](#stm32)　·　[51 单片机](#mcu51)　·　[ESP32-S3](#esp32)　·　[模拟电路与电源](#analog)　·　[计算机视觉与本地 AI](#ai)　·　[网页与可视化](#web)

<a id="k3568"></a>

### RK3568 + FPGA

| 项目 | 内容 |
|:---|:---|
| [小紫智驾](https://github.com/Macchiato-7782/rk3568-fpga-adas) | 第九届（2026）全国大学生嵌入式芯片与系统设计竞赛 FPGA 创新设计赛道 · 紫光同创赛题 3。多路感知、3D 座舱与车身灯带联动。 [演示视频](https://github.com/Macchiato-7782/rk3568-fpga-adas/releases/download/v1.0.0/demo.mp4) · [模型](https://github.com/Macchiato-7782/rk3568-fpga-adas/releases/tag/v1.0.0) |

<a id="ax7010"></a>

### AX7010 · Zynq

| 项目 | 内容 |
|:---|:---|
| [双屏共享终端](https://github.com/Macchiato-7782/AX7010_Shared_Console) | HDMI、480×272 LCD 与串口共享同一个 tmux 会话，含 Vivado 工程与板端配置 |

<a id="stm32"></a>

### STM32

| 项目 | 内容 |
|:---|:---|
| [LCR 电感测量仪](https://github.com/Macchiato-7782/lcr-meter-proteus) | 用 Goertzel 算法计算阻抗、相位、电感与 ESR，含固件和 Proteus 仿真 |
| [局域网观测实验](https://github.com/Macchiato-7782/bw16-stm32-lan-lab) | Wi-Fi 与 BLE 观测、离线 PCAP 分析、合成样本和双板接线记录 |

<a id="mcu51"></a>

### 51 单片机 · 8051

| 项目 | 内容 |
|:---|:---|
| [外设基础实验](https://github.com/Macchiato-7782/51-mcu-proteus-labs) | 从 LED、数码管与按键到中断、定时器、UART、I²C 和 SPI 的 Proteus 实验 |
| [多模式电机控制](https://github.com/Macchiato-7782/motor-control-proteus) | 直流电机 PWM 调速、舵机角度控制与步进电机驱动，含 Proteus 仿真 |
| [超声波倒车雷达](https://github.com/Macchiato-7782/reverse-radar-proteus) | HC-SR04 测距、LCD1602 距离显示和分级声光提示，含 Proteus 仿真 |
| [电感分拣装置](https://github.com/Macchiato-7782/inductance-sorter-8051) | LC 振荡测频、参数校准、LCD1602 显示和舵机分拣，含 Proteus 仿真 |

<a id="esp32"></a>

### ESP32-S3

| 项目 | 内容 |
|:---|:---|
| [与你，一天天](https://github.com/Macchiato-7782/InkCalendar) | 三色墨水屏日历，支持节气、天气、纪念日、手机配网与图片转换 |

<a id="analog"></a>

### 模拟电路与电源

| 项目 | 内容 |
|:---|:---|
| [运算放大器](https://github.com/Macchiato-7782/opamp-proteus) | 基础运放和音频放大两套 Proteus 原理图，观察偏置、反馈与增益 |
| [电源拓扑](https://github.com/Macchiato-7782/power-supply-proteus) | Buck 降压、Boost 升压和 LM317 线性稳压的 Proteus 仿真 |

<a id="ai"></a>

### 计算机视觉与本地 AI

| 项目 | 内容 |
|:---|:---|
| [人体跌倒检测](https://github.com/Macchiato-7782/-YOLOv8-Pose-) | 单、双摄像头实时跌倒检测，结合姿态、轨迹和双视角交叉验证 |
| [微信本地助手](https://github.com/Macchiato-7782/wechat-ollama-bot) | 用本地模型生成微信回复，支持上下文和可配置提示词 |

<a id="web"></a>

### 网页与可视化

| 项目 | 内容 |
|:---|:---|
| [八千里路](https://github.com/Macchiato-7782/ride-atlas) | 交互式骑行路线地图，单页 HTML 实现 |
