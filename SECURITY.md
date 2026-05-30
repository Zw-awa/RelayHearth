# Security Policy

[English](./SECURITY.md) | [简体中文](./SECURITY.zh-CN.md) | [繁體中文](./SECURITY.zh-TW.md)

## Reporting a Vulnerability

Do not open a public issue for problems that could reasonably be abused as a security vulnerability.

If a report involves any of the following, report it privately first:

- unauthorized device control
- broker or API authentication bypass
- credential, token, or secret exposure
- unsafe `Wi-Fi` provisioning, onboarding, or update behavior
- unsafe remote-access behavior in self-hosted deployments
- command injection or remote code execution
- `PostgreSQL` credential or data exposure
- robotics bridge behavior that could trigger unsafe actions from an untrusted path
- unsafe `LLM` / `MCP` automation paths that could issue privileged actions unexpectedly

Include:

- a short summary
- the affected subsystem
- reproduction steps if known
- likely impact
- suggested mitigation if available

## What Counts as a Security Issue Here

Examples include:

- insecure device onboarding or provisioning
- weak or bypassable access control for hub services
- unsafe `MQTT` command handling across trust boundaries
- unsafe OTA or bootloader upgrade behavior
- unsafe remote-access defaults or exposed management surfaces
- storage or backup behavior that leaks sensitive data
- secrets accidentally committed into the repository
- insecure OTA or update flows once they exist
- `ROS 2` or robotics bridge behavior that exposes privileged control without proper authorization

## What Is Usually Not a Security Report

The following are usually **not** security issues:

- a sensor reading the wrong value
- an unfinished automation rule
- unsupported third-party board behavior
- wiring mistakes, soldering mistakes, or damaged parts
- a prototype being unstable because it is incomplete
- local experiments outside the documented setup
- a generic bug without a plausible security angle

Those should usually be handled as:

- a public bug report
- a question / support issue
- or a local hardware debugging task

## Scope Boundaries

RelayHearth is an open engineering project in active development.
The security process is intended for vulnerabilities in the repository's own code, configuration, documented flows, and supported deployment patterns.

It is not intended to triage every problem in:

- unofficial forks or modifications
- unsupported hardware revisions
- user-specific wiring quality
- off-spec deployments
- undocumented network layouts

## Support Level

At this stage, security review and response are best-effort.
Response time may vary.

## Disclosure Guidance

Please allow time for review and mitigation before publishing detailed exploit steps.
Coordinated disclosure is preferred.
