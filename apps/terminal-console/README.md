# Terminal Console

[English](./README.md) | [简体中文](./README.zh-CN.md)

The terminal console is the initial RelayHearth control client. It is planned as
a Rust application using:

- `clap` for scriptable commands
- `ratatui` for the interactive terminal interface

Its initial scope includes:

- device discovery, registration, and status
- manual control with command acknowledgements
- current state and single-device history
- active alerts and recent events
- basic operational diagnostics

The client should use stable edge-service APIs rather than access PostgreSQL
directly or own core business rules. Direct broker access should remain limited
to explicit diagnostic workflows.

A graphical client may be evaluated later after these APIs and workflows are
stable.
