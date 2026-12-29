# Gate Tampering

[Docs](../../README.md) · [Checks Index](../INDEX.md) · **Gate Tampering**

---

## Overview

Reports a pull request that changes the gate's own settings (pr-checkmate.json, gitleaks, lint, format and spelling configs) or adds a suppression comment such as `gitleaks:allow` or `eslint-disable`. Each can be legitimate, so it warns by default.

| Property     | Value                             |
| ------------ | --------------------------------- |
| Display name | `Gate Tampering`                  |
| Phase        | `informational`                   |
| CLI command  | `npx pr-checkmate gate-tampering` |
| Config key   | `gateTampering`                   |

## Configuration

| Key                         | Default         | Meaning                                                 |
| --------------------------- | --------------- | ------------------------------------------------------- |
| `gateTampering.enabled`     | `true`          | Set `false` to skip the check                           |
| `gateTampering.severity`    | see Notes       | `error` fails the run, `warn` advises                   |
| `gateTampering.paths`       | `built-in list` | Gate config globs                                       |
| `gateTampering.markers`     | `built-in list` | Suppression markers                                     |
| `gateTampering.ignorePaths` | `[]`            | Files to skip (Markdown is skipped for markers already) |

The universal `severity: { "Gate Tampering": "off" | "warn" | "error" }` works too.

## Notes

Needs a diff range.
