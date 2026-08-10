# 边缘中枢

[English](./README.md) | [简体中文](./README.zh-CN.md)

边缘中枢是 `RelayHearth` 在本地网络中的核心部分。

它后续主要会运行在这些硬件上：

- `RK3588` 这类 Linux 板卡
- 迷你主机
- 小型家用服务器

从用户视角看，这一层后续会主要承担：

- broker 集成
- 本地自动化
- 设备协同
- 历史与存储
- 通知
- 面向 Rust CLI / TUI 与后续客户端的 API 和事件流

公开子区域：

- [`broker/`](./broker/README.md)
- [`services/`](./services/README.md)
