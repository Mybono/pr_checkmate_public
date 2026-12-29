# Package Manager Config

[Docs](../../README.md) · [Checks Index](../INDEX.md) · **Package Manager Config**

---

## Overview

Reports added lines in `.npmrc`, `.yarnrc.yml`, `pip.conf` and similar that move the registry, set credentials or a proxy, or run code on install.

| Property     | Value                              |
| ------------ | ---------------------------------- |
| Display name | `Package Manager Config`           |
| Phase        | `blocking`                         |
| CLI command  | `npx pr-checkmate package-manager` |
| Config key   | `packageManagerGuard`              |

## Configuration

| Key                               | Default         | Meaning                               |
| --------------------------------- | --------------- | ------------------------------------- |
| `packageManagerGuard.enabled`     | `true`          | Set `false` to skip the check         |
| `packageManagerGuard.severity`    | see Notes       | `error` fails the run, `warn` advises |
| `packageManagerGuard.files`       | `built-in list` | File globs                            |
| `packageManagerGuard.patterns`    | `built-in list` | Regular expressions for added lines   |
| `packageManagerGuard.ignorePaths` | `[]`            | Files to skip                         |

The universal `severity: { "Package Manager Config": "off" | "warn" | "error" }` works too.

## Notes

Needs a diff range. The value of a setting is never printed.
