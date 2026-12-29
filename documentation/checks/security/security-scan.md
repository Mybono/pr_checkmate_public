# Security Scan

[Docs](../../README.md) · [Checks Index](../INDEX.md) · [Diff Security](diff-security.md) · [Dockerfile Security](dockerfile-security.md) · [Migration Safety](migration-safety.md) · **Security Scan** · [Sensitive Files](sensitive-files.md) · [Workflow Security](workflow-security.md) · [Agent Instructions](agent-instructions.md)

---

## Overview

Secret scanning with [gitleaks](https://github.com/gitleaks/gitleaks). Secrets found → **fail**.

The binary is downloaded from the gitleaks release page and run only if its archive matches the
SHA-256 pinned in pr-checkmate (or `security.gitleaks.sha256`, or for other versions the release's
checksum file). Runners that install gitleaks themselves set `PR_CHECKMATE_GITLEAKS_BIN`.

In a diff run every commit of the range is scanned, and the final state of the changed files. With no
diff range the commit history is scanned.

A scan that could not run (no download, checksum mismatch, gitleaks error) **fails** by default; set
`run.onToolFailure` to `"warn"` to only report it.

| Property     | Value                                  |
| ------------ | -------------------------------------- |
| Display name | `Security Scan`                        |
| Phase        | `blocking`                             |
| CLI command  | `npx pr-checkmate security`            |
| Config key   | `security.gitleaks`                    |
| Source       | `src/core/checks/security/security.ts` |

## Configuration

| Key                                        | Type    | Default                    | Meaning                                           |
| ------------------------------------------ | ------- | -------------------------- | ------------------------------------------------- |
| `security.gitleaks.enabled`                | boolean | `true`                     | Set `false` to skip the check                     |
| `security.gitleaks.version`                | string  | `"8.30.0"`                 | gitleaks release, digits and dots only            |
| `security.gitleaks.sha256`                 | string  | pinned                     | Archive checksum for another version              |
| `security.gitleaks.depth`                  | integer | unset                      | Caps the history scan without a diff range        |
| `security.gitleaks.allowNewInlineComments` | boolean | `false` with base settings | Whether a `gitleaks:allow` added by the PR counts |

`.gitleaks.toml`, `gitleaks.toml`, `.gitleaks/config.toml` and `.gitleaksignore` are honoured. In a CI
pull-request run they are read from the base branch (see `policy.source`), so a new exception applies
after merge. `.gitleaksrc` is not read.

## Disabling

```json
{ "security": { "gitleaks": { "enabled": false } } }
```

Or demote a real finding to a warning — rarely a good idea for secrets:

```json
{ "severity": { "Security Scan": "warn" } }
```
