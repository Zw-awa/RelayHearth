# Contributing to RelayHearth

[English](./CONTRIBUTING.md) | [简体中文](./CONTRIBUTING.zh-CN.md) | [繁體中文](./CONTRIBUTING.zh-TW.md)

RelayHearth is a smart-home and edge-automation project, so useful contributions are not limited to application code.

We welcome improvements in:

- `ESP32` firmware
- node and gateway hardware notes
- `MQTT` contracts, provisioning flows, and OTA-related interfaces
- edge services and deployment assets
- local-LAN operation and self-hosted deployment
- later optional remote-access work
- `PostgreSQL` schema and storage-related work
- Rust CLI / TUI behavior and interaction design
- later optional graphical-client work
- optional `ROS 2` bridge work
- future voice / `LLM` / `MCP` / `RL` experimentation
- documentation, tooling, and reproducibility

## Before You Start

For large or architectural changes, open an issue first.
This is especially important if the change touches:

- device message contracts
- broker / auth / provisioning rules
- `Wi-Fi` onboarding or LAN operation flows
- optional future remote-access flows
- bootloader or OTA behavior
- `PostgreSQL` schema, retention, or migration assumptions
- hub-to-robotics boundaries
- storage model and retention assumptions
- repository layout or deployment strategy

Useful starting points:

- [`README.md`](./README.md)
- [`docs/README.md`](./docs/README.md)
- [`contracts/README.md`](./contracts/README.md)

## Contribution Principles

Good changes should improve one or more of these:

- clarity
- reliability
- safety
- maintainability
- reproducibility

Avoid adding complexity without a clear user or system benefit.

## Scope Guidance

RelayHearth has a deliberate split between core and experimental work:

- core: smart-home nodes, `Wi-Fi` onboarding, LAN-first operation, edge services, `MQTT`, `PostgreSQL`, monitoring, the Rust CLI / TUI, self-hosted deployment, OTA boundary planning
- optional extension: `ROS 2` integrations for higher-end subsystems
- experimental: voice, `LLM`, `MCP`, and `RL` work under optional extension paths until they justify a more stable home

Do not merge experimental ideas into the core path unless there is a strong justification and the operational impact is documented.

## Expected Pull Request Quality

For code changes, explain:

- what behavior changed
- how it was validated
- what hardware, broker, or network assumptions were made
- whether docs, schemas, or deployment assets were updated

For contract changes, include:

- the exact topic or payload change
- backward-compatibility expectations
- migration notes if existing nodes would break

For hardware changes, include:

- the affected node or gateway role
- pin, power, or interface assumptions
- whether firmware or docs also need updates

## Validation Expectations

When possible, include one or more of:

- local build results
- simulator or bench test notes
- terminal recordings or screenshots of the CLI / TUI
- broker / topic examples
- logs showing the changed behavior

## Style Expectations

- Prefer direct, technical writing over marketing language.
- Keep docs readable to contributors who only know one subsystem.
- Favor incremental, reviewable changes over broad speculative rewrites.
- Add rationale when the decision is not obvious from the diff alone.

## Questions and Support

If you are not sure where to start, open a support issue and describe:

- which area you want to work on
- what you already read or tested
- what is blocking you

## License

By contributing to this repository, you agree that your contributions will be licensed under the Apache License 2.0 included in this repository.
