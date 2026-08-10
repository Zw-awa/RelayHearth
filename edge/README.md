# Edge

[English](./README.md) | [简体中文](./README.zh-CN.md)

The edge hub is the local core of RelayHearth.

It is intended to run on hardware such as:

- `RK3588` class Linux SBCs
- mini PCs
- small home servers

From a user point of view, this side of the system is expected to provide:

- broker integration
- local automation
- device coordination
- history and storage
- notifications
- APIs and event streams for the Rust CLI / TUI and later clients

Public subareas:

- [`broker/`](./broker/README.md)
- [`services/`](./services/README.md)
