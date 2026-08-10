# Qt Console (Later Direction)

The Qt console is retained as a possible later graphical client for desktop and tablet use. It is not part of the initial implementation baseline.

Its user-facing role is expected to include:

- device onboarding and overview
- room / zone dashboards
- live state monitoring
- manual control and automation management
- alert visibility and acknowledgment

The goal is to make day-to-day control simple and local-first rather than cloud-dependent.

Current status:

- the initial client priority is the Rust CLI / TUI in `apps/terminal-console/`
- Qt will be reconsidered after the edge APIs and core workflows are stable
- no production Qt implementation is planned for the first phase

This page only preserves a possible later graphical-client direction.
