# XiaoZhi ESP32 代码功能分析

这是一个 **ESP32 嵌入式 AI 语音助手**，从代码可以看出它实现了完整的语音交互系统。

## 核心工作流程

```
用户说话 → 麦克风采集 → 唤醒词检测 → 音频编码(OPUS) → 发送到服务器
                                                              ↓
显示回复 ← 扬声器播放 ← 音频解码(OPUS) ← 接收TTS音频 ← 服务器处理(ASR+LLM+TTS)
```

## 设备状态机

源码位置: `main/device_state.h:4-16`

| 状态 | 说明 |
|------|------|
| `Starting` | 启动中，初始化硬件 |
| `WifiConfiguring` | Wi-Fi 配网模式 |
| `Activating` | 设备激活/版本检查 |
| `Idle` | 待机，等待唤醒词 |
| `Connecting` | 连接服务器中 |
| `Listening` | 正在听用户说话 |
| `Speaking` | 正在播放 AI 回复 |
| `Upgrading` | OTA 固件升级中 |

## 主要功能模块

### 1. 事件驱动主循环

源码位置: `main/application.cc:165-259`

使用 FreeRTOS EventGroup 处理 13 种事件：
- 网络连接/断开
- 唤醒词检测
- VAD 变化
- 音频发送
- 状态切换
- 时钟定时
- 错误处理
- 等等

### 2. 音频服务

源码位置: `main/audio/audio_service.h:28-37`

```
数据流1: MIC → 音频处理(VAD/AEC) → 编码队列 → OPUS编码 → 发送队列 → 服务器
数据流2: 服务器 → 解码队列 → OPUS解码 → 播放队列 → 扬声器
```

音频服务使用三个 FreeRTOS 任务：
- `AudioInputTask`: 麦克风输入采集
- `AudioOutputTask`: 扬声器输出播放
- `OpusCodecTask`: OPUS 编解码

### 3. 通信协议

源码位置: `main/application.cc:471-608`

支持两种协议：
- **WebSocket**: 实时双向通信
- **MQTT+UDP**: 混合协议

处理的 JSON 消息类型：
| 类型 | 说明 |
|------|------|
| `tts` | 语音合成状态 (start/stop/sentence_start) |
| `stt` | 语音识别结果 |
| `llm` | LLM 情绪状态 |
| `mcp` | MCP 工具调用 |
| `system` | 系统命令 (如 reboot) |
| `alert` | 警告消息 |

### 4. 唤醒词检测

- 支持 ESP-SR AFE 唤醒词
- 支持自定义唤醒词
- 检测到后触发 `MAIN_EVENT_WAKE_WORD_DETECTED` 事件
- 可在 Speaking 状态下打断 AI 回复

### 5. OTA 升级

源码位置: `main/application.cc:892-942`

- 启动时自动检查新版本
- 支持固件在线升级
- 支持资源文件在线升级
- 升级进度实时显示

### 6. MCP 服务器

- 设备端工具：控制 LED、舵机、GPIO 等
- 响应云端 LLM 的工具调用请求
- 支持扩展自定义工具

## 关键技术特点

| 特性 | 实现 |
|------|------|
| **AEC 回声消除** | 支持设备端或服务端 AEC |
| **OPUS 编解码** | 60ms 帧长，16kHz 采样率 |
| **三种监听模式** | AutoStop / ManualStop / Realtime |
| **多语言** | 40+ 种语言本地化 |
| **功耗管理** | 低功耗/高性能模式切换 |

## 目录结构

```
main/
├── main.cc                 # 入口函数
├── application.cc/.h       # 主应用类（核心事件循环）
├── device_state.h          # 设备状态定义
├── device_state_machine.cc # 设备状态机
├── mcp_server.cc/.h        # MCP 协议服务器
├── ota.cc/.h               # OTA 固件升级
├── settings.cc/.h          # 设备设置管理
├── system_info.cc/.h       # 系统信息
│
├── audio/                  # 音频处理模块
│   ├── audio_service.cc/.h # 核心音频服务
│   ├── audio_codec.cc/.h   # 音频编解码器 HAL
│   ├── audio_processor.cc  # 音频处理器
│   ├── wake_word.cc/.h     # 唤醒词检测
│   └── codecs/             # 多种音频编解码器实现
│
├── display/                # 显示驱动模块
│   ├── lcd_display.cc      # LCD 显示驱动
│   ├── oled_display.cc     # OLED 显示驱动
│   └── lvgl_display/       # LVGL GUI 框架
│
├── protocols/              # 通信协议实现
│   ├── websocket_protocol.cc
│   └── mqtt_protocol.cc
│
├── led/                    # LED 控制模块
│
├── boards/                 # 115+ 块板子的硬件适配
│
└── assets/                 # 静态资源和本地化
```

## 总结

这是一个**完整的嵌入式语音 AI 助手系统**：

1. 用户说出唤醒词后，设备被激活
2. 设备采集用户语音，OPUS 编码后发送到云端
3. 云端进行语音识别 (ASR) + LLM 推理 + 语音合成 (TTS)
4. 设备接收 TTS 音频流，解码后播放
5. 同时在屏幕上显示对话内容和 AI 表情
6. 支持 MCP 协议扩展设备和云端能力
