# Trojan Source

[Docs](../../README.md) · [Checks Index](../INDEX.md) · **Trojan Source**

---

## Overview

Finds bidirectional controls, which make code read differently from how it runs, and zero-width characters.

| Property     | Value                            |
| ------------ | -------------------------------- |
| Display name | `Trojan Source`                  |
| Phase        | `blocking`                       |
| CLI command  | `npx pr-checkmate trojan-source` |
| Config key   | `trojanSource`                   |

## Configuration

| Key                           | Default   | Meaning                               |
| ----------------------------- | --------- | ------------------------------------- |
| `trojanSource.enabled`        | `true`    | Set `false` to skip the check         |
| `trojanSource.severity`       | see Notes | `error` fails the run, `warn` advises |
| `trojanSource.checkInvisible` | `true`    | Also report zero-width characters     |
| `trojanSource.ignorePaths`    | `[]`      | Files to skip                         |

The universal `severity: { "Trojan Source": "off" | "warn" | "error" }` works too.

## Notes

Without `severity`, bidirectional controls fail and zero-width characters warn. Joiners and direction marks used by emoji and scripts are not reported.
