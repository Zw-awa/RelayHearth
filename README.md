# RelayHearth

[English](./README.md) | [简体中文](./README.zh-CN.md) | [繁體中文](./README.zh-TW.md)

RelayHearth is an open-source, self-hosted smart home and monitoring platform built around `ESP32` devices, `MQTT`, a local edge hub, and a Rust terminal client. It is intended for user-owned deployments rather than a shared public cloud service.

## Intended Core Capability Set

The intended user-facing capability set includes:

- `ESP32`-based nodes for sensing, switching, monitoring, and light actuation
- `Wi-Fi` connectivity and onboarding for device nodes
- local `MQTT` messaging between nodes, hub services, and control surfaces
- local-LAN control and monitoring as the first operational baseline
- a Rust terminal client built with `clap` and `ratatui` for setup, monitoring, and manual control
- `PostgreSQL`-backed storage for history, events, and state-related data
- bootloader-based OTA upgrade paths for supported devices

## Deployment Model

RelayHearth is meant to be self-hosted.
The initial baseline is local-LAN use inside your own network.
Remote access to your own installation is a possible later direction, but it is not part of the first stable promise.
RelayHearth is not intended to become a public multi-tenant cloud platform.

## Future Directions

These are important directions, but they are not the baseline story of the project:

- optional remote access beyond the local network
- optional `ROS 2` bridges for higher-end robotics such as mechanical arms
- `MCP` integrations for controlled tool-like automation workflows
- `RL` experiments for advanced robotic or task policies
- voice input and speech recognition
- `LLM`-assisted control, summarization, and operator workflows
- `LLM + MCP` orchestration for supported user-owned deployments
- an optional graphical client, including a possible future `Qt` desktop / tablet console

## Current Status

`Public planning / early repository setup`

RelayHearth is not presented as a finished product today.
At the moment, this repository mainly serves as the public home for the project's direction, scope, and upcoming component areas.
Concrete firmware, edge, and console implementations are expected to appear incrementally.

## Public Entry Points

- [`hardware/README.md`](./hardware/README.md): public hardware notes for nodes and gateways
- [`firmware/README.md`](./firmware/README.md): public firmware-facing notes for `ESP32` devices
- [`edge/README.md`](./edge/README.md): local hub and edge-side overview
- [`apps/terminal-console/README.md`](./apps/terminal-console/README.md): the initial CLI / TUI control experience
- [`apps/qt-console/README.md`](./apps/qt-console/README.md): a possible later graphical client
- [`robotics/README.md`](./robotics/README.md): optional robotics extension path
- [`docs/README.md`](./docs/README.md): public documentation entry

## What You Should Expect Right Now

If you are visiting this repository today, the most useful things you can expect are:

- a clear project direction
- a stable public scope for the smart-home core
- public notes about planned device, hub, and console roles
- a visible split between the core platform and future higher-end extensions

If you are looking for a fully released implementation already checked into the repository, this project is not at that stage yet.

## What It Is Not Trying To Be Right Now

- a generic public cloud IoT service
- a hard-real-time robotics controller over `MQTT`
- a public shared platform that hosts devices for unrelated users
- a promise of broad compatibility before the core path is stable
- an `RL`-driven, `LLM`-first, or agent-centric platform from day one

## Contributing

Read [`CONTRIBUTING.md`](./CONTRIBUTING.md) before opening large changes.

## License

This repository is licensed under the Apache License 2.0.
