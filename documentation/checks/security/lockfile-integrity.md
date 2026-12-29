# Lockfile Integrity

[Docs](../../README.md) · [Checks Index](../INDEX.md) · **Lockfile Integrity**

---

## Overview

Checks that lockfile entries download from an allowed registry over HTTPS, carry an integrity hash, and do not change the hash of an unchanged version.

| Property     | Value                                 |
| ------------ | ------------------------------------- |
| Display name | `Lockfile Integrity`                  |
| Phase        | `blocking`                            |
| CLI command  | `npx pr-checkmate lockfile-integrity` |
| Config key   | `lockfileIntegrity`                   |

## Configuration

| Key                                  | Default                   | Meaning                                                  |
| ------------------------------------ | ------------------------- | -------------------------------------------------------- |
| `lockfileIntegrity.enabled`          | `true`                    | Set `false` to skip the check                            |
| `lockfileIntegrity.severity`         | see Notes                 | `error` fails the run, `warn` advises                    |
| `lockfileIntegrity.allowedHosts`     | `npm and yarn registries` | Allowed hosts; registries in the base `.npmrc` are added |
| `lockfileIntegrity.requireIntegrity` | `true`                    | Report entries without a hash                            |
| `lockfileIntegrity.ignorePaths`      | `[]`                      | Lockfiles to skip                                        |

The universal `severity: { "Lockfile Integrity": "off" | "warn" | "error" }` works too.

## Notes

`yarn.lock` and `pnpm-lock.yaml` are checked for hosts only.
