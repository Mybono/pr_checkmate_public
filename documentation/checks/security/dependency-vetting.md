# Dependency Vetting

[Docs](../../README.md) · [Checks Index](../INDEX.md) · **Dependency Vetting**

---

## Overview

Looks up every newly added npm or PyPI dependency: nonexistent names, known-malicious or seriously vulnerable versions. Sends the package name and version to the public registry and to OSV.

| Property     | Value                                 |
| ------------ | ------------------------------------- |
| Display name | `Dependency Vetting`                  |
| Phase        | `blocking`                            |
| CLI command  | `npx pr-checkmate dependency-vetting` |
| Config key   | `dependencyVetting`                   |

## Configuration

| Key                                 | Default   | Meaning                                             |
| ----------------------------------- | --------- | --------------------------------------------------- |
| `dependencyVetting.enabled`         | `true`    | Set `false` to skip the check                       |
| `dependencyVetting.severity`        | see Notes | `error` fails the run, `warn` advises               |
| `dependencyVetting.ignore`          | `[]`      | Names or globs never looked up                      |
| `dependencyVetting.reportReview`    | `false`   | Also report new, rarely used or look-alike packages |
| `dependencyVetting.maxDependencies` | `30`      | Lookups per run                                     |

The universal `severity: { "Dependency Vetting": "off" | "warn" | "error" }` works too.

## Notes

Needs a diff range. Workspace packages and scopes with their own registry in the base `.npmrc` are not looked up. A failed lookup follows `run.onToolFailure`.
