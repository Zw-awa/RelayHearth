# RelayHearth

[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md)

`RelayHearth` 是一个开源、可自建部署的智能家居与监控平台，核心路线围绕 `ESP32` 设备、`MQTT`、本地边缘中枢与 Rust 终端客户端。它面向的是用户自有部署，而不是共用型公有云服务。

## 预期核心能力

当前规划中的用户能力主要包括：

- 基于 `ESP32` 的传感、开关、监控与轻量执行节点
- 设备节点的 `Wi-Fi` 连接与配网能力
- 节点、中枢服务与控制界面之间的本地 `MQTT` 消息流
- 以局域网内控制与监控为第一阶段运行基线
- 基于 `clap` 与 `ratatui`、用于配置、监控与手动控制的 Rust CLI / TUI
- 基于 `PostgreSQL` 的历史、事件与状态相关数据存储
- 面向受支持设备的 bootloader 型 OTA 升级路径

## 部署模型

`RelayHearth` 的定位是自建部署。
第一阶段默认只考虑你自己网络内部的局域网使用。
后续是否支持你从局域网外访问自己的部署，可以作为后续方向再评估，但不属于第一阶段稳定承诺。
项目不会做成多租户的公用云平台。

## 未来方向

以下方向重要，但不会替代项目的基线主线：

- 可选的局域网外远程访问能力
- 面向机械臂等高阶设备的可选 `ROS 2` 桥接
- 面向受控自动化流程的 `MCP` 集成
- 面向高级机器人或任务策略的 `RL` 实验
- 语音输入与语音识别
- `LLM` 辅助控制、摘要与操作流程
- 面向用户自有部署的 `LLM + MCP` 协同控制能力
- 可选的图形客户端，包括后续再评估的 `Qt` 桌面 / 平板控制台

## 当前状态

`公开规划中 / 仓库早期搭建阶段`

`RelayHearth` 现在并不是一个已经完工的成品仓库。
当前仓库更像这个项目的公开主仓，主要用于对外说明项目方向、范围和后续组件分工。
具体的固件、边缘服务和控制台实现，会随着阶段推进逐步进入仓库。

## 公开入口

- [`hardware/README.zh-CN.md`](./hardware/README.zh-CN.md)：节点与网关的公开硬件说明
- [`firmware/README.zh-CN.md`](./firmware/README.zh-CN.md)：`ESP32` 设备侧相关公开说明
- [`edge/README.zh-CN.md`](./edge/README.zh-CN.md)：本地中枢 / 边缘侧概览
- [`apps/terminal-console/README.md`](./apps/terminal-console/README.md)：第一阶段 CLI / TUI 控制端
- [`apps/qt-console/README.md`](./apps/qt-console/README.md)：后续可选的图形客户端方向
- [`robotics/README.zh-CN.md`](./robotics/README.zh-CN.md)：可选的机器人扩展方向
- [`docs/README.zh-CN.md`](./docs/README.zh-CN.md)：公开文档入口

## 现在可以期待什么

如果你现在访问这个仓库，最值得期待的是：

- 清晰的项目方向
- 稳定的智能家居主线范围
- 公开的设备、中枢与控制台角色说明
- 主线平台与未来高阶扩展之间清楚的边界

如果你现在期待的是“仓库里已经有完整可运行实现”，那这个项目目前还没有到那个阶段。

## 现在不打算把它做成什么

- 通用型公有云 IoT 平台
- 通过 `MQTT` 直接承载机械臂实时控制
- 为不相关用户提供共用型公用平台
- 在核心链路稳定前就承诺大范围生态兼容
- 一开始就以 `RL`、`LLM` 或 agent 为项目主叙事

## 贡献

在做大改动前先看 [`CONTRIBUTING.md`](./CONTRIBUTING.md)。

## 许可证

本仓库采用 Apache License 2.0。
