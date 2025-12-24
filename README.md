# LVGL Starter Kit for VS Code

> 一键点亮你的 ESP32 + LVGL 屏幕  
> Make ESP32 + LVGL development feel like a desktop IDE.

[English](#english) | [中文](#中文说明) |


## English

LVGL Starter Kit is a VS Code extension designed for **ESP32 + LVGL displays**.  
It streamlines the entire workflow—from flashing firmware to running demos—making MicroPython + LVGL development fast and approachable.

---

### Features

- Automatic serial port detection and connection  
- One-click flashing of bundled ESP32 + MicroPython + LVGL firmware  
- Built-in LVGL demo projects for quick screen verification  
- Integrated serial REPL console with readable debug output  
- **Windows only** at the moment

---

### Getting Started

![Demo](/docs/demo.gif)

---

### Wiring

Please refer to the wiring diagrams in the `docs/` directory for your specific **chip and display model**.

---

### Troubleshooting

If nothing appears on the screen after running a demo:

1. Check that the USB serial port is visible on your system  
2. Re-flash the default firmware from the control panel  
3. Verify file synchronization logs in the output console  
4. Double-check wiring against the documentation  
5. In the REPL, run:
   ```python
   import lvgl
   lvgl.init()
   ```
   If `lvgl` is missing, the firmware is incorrect.

---

### FAQ

**Serial port not detected**  
Install the correct USB-to-serial driver and verify the cable.

**Flash timeout or failure**  
Ensure the board is in download mode and retry.

**Control panel does not open**  
Update VS Code to version 1.90 or later.

**White screen with no errors**  
Usually caused by mismatched display model or pin configuration.

---

## Feedback & Roadmap

We actively welcome feedback and feature requests, including:

- Support for additional displays (ILI9341, GC9A01, SSD1306, ST7735, etc.)  
- Different LVGL versions (8.x, 9.x)  
- More demos (animations, touch, UI widgets, images)

Please open an issue on GitHub using the **Feature request** template:  
https://github.com/abyssalyanbin/mp-starterkit/issues

Every suggestion is reviewed and helps shape future releases.


---

## 中文说明

LVGL Starter Kit 是一个专为 **ESP32 + LVGL 显示屏** 设计的 VS Code 扩展，  
帮助你快速完成从烧录固件到运行 Demo 的完整流程，让 MicroPython + LVGL 的上手成本大幅降低。

---

### 功能概述

- 自动识别串口设备并快速连接  
- 一键烧录内置的 ESP32 + MicroPython + LVGL 固件  
- 内置 LVGL 示例，直接运行验证屏幕  
- 集成串口 REPL 控制台，支持交互与调试输出  
- 当前版本 **仅支持 Windows**

---

### 使用步骤

![Demo](/docs/demo.gif)

---

### 接线说明

请查看 `docs/` 目录下对应的 **芯片型号 + 屏幕型号** 接线图。

---

### 未点亮排查指南

如果运行示例后屏幕没有显示，请按以下顺序检查：

1. **设备连接**  
   重新插拔 USB 数据线，确认系统中出现串口设备。  
   若未出现，请安装对应驱动（CH340 / CP210x）。

2. **固件状态**  
   在控制面板中点击“烧录默认固件”，等待完成。  
   若失败，请按住开发板 BOOT 键重新尝试。

3. **文件同步**  
   查看控制台是否有 `fs cp` 成功日志。  
   如果提示空间不足，可先清空设备文件系统。

4. **屏幕接线**  
   对照文档检查引脚定义是否与示例匹配，确认供电电压正确。

5. **LVGL 初始化**  
   在 REPL 中执行：
   ```python
   import lvgl
   lvgl.init()
   ```
   如果提示找不到 `lvgl`，说明固件不匹配，需要重新烧录内置固件。

---

### 常见问题

**未识别到串口**  
通常是串口驱动未安装或数据线问题。

**烧录失败或超时**  
请确认已进入下载模式，必要时更换 USB 线或接口。

**控制面板无法打开**  
请升级 VS Code 至 1.90 以上，然后执行命令  
`LVGL Starter Kit: 打开控制面板`

**白屏但无报错**  
大多是屏幕型号或引脚定义不匹配导致。


---
### 反馈与问题！！！
GitHub:https://github.com/abyssalyanbin/mp-starterkit/issues
gitee :https://gitee.com/abyssalyanbin/mp-starterkit/issues


