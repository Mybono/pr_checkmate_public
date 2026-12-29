# Committed Artifacts

[Docs](../../README.md) · [Checks Index](../INDEX.md) · **Committed Artifacts**

---

## Overview

Reports binaries, committed `node_modules` or virtualenvs, files that became executable without a shebang, and symlinks leading outside the repository.

| Property     | Value                        |
| ------------ | ---------------------------- |
| Display name | `Committed Artifacts`        |
| Phase        | `informational`              |
| CLI command  | `npx pr-checkmate artifacts` |
| Config key   | `committedArtifacts`         |

## Configuration

| Key                                   | Default         | Meaning                               |
| ------------------------------------- | --------------- | ------------------------------------- |
| `committedArtifacts.enabled`          | `true`          | Set `false` to skip the check         |
| `committedArtifacts.severity`         | see Notes       | `error` fails the run, `warn` advises |
| `committedArtifacts.binaries`         | `true`          | Binary files                          |
| `committedArtifacts.executables`      | `true`          | New executables                       |
| `committedArtifacts.symlinks`         | `true`          | Escaping links                        |
| `committedArtifacts.vendoredDirs`     | `true`          | Installed dependencies                |
| `committedArtifacts.binaryExtensions` | `built-in list` | Extensions counted as binary          |
| `committedArtifacts.ignorePaths`      | `[]`            | Files to skip                         |

The universal `severity: { "Committed Artifacts": "off" | "warn" | "error" }` works too.

## Notes

Warns by default.
