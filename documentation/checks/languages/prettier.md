# Prettier

[Docs](../../README.md) · [Checks Index](../INDEX.md) · [ESLint](eslint.md) · [TypeScript](typecheck.md) ·
**Prettier** · [Ruff Lint](python-lint.md) · [Ruff Format](python-format.md) ·
[Python Types](python-typecheck.md) · [C++ Format](cpp-format.md) · [SwiftLint](swift-lint.md) ·
[ktlint](kotlin-lint.md) · [Go Vet](go-lint.md) · [Go Format](go-format.md) · [Clippy](rust-lint.md) ·
[Rustfmt](rust-format.md) · [C# Format](csharp-format.md) · [RuboCop](ruby-lint.md) ·
[PHP CS Fixer](php-format.md) · [ShellCheck](shellcheck.md)

---

## Overview

Checks (or rewrites) formatting of changed TypeScript/JavaScript/JSON/Markdown files with
Prettier, bundled so no local install is required.

**Your own Prettier config wins.** If the repository contains any of these files, they are
passed straight to Prettier and pr-checkmate's own defaults are not merged in at all:

```text
.prettierrc · .prettierrc.json · .prettierrc.js · prettier.config.js
```

Only when none of those exists does the check write a temporary `.prettierrc.temp.json`
combining pr-checkmate's bundled defaults with the `prettier.rules` block from
`pr-checkmate.json` (see [Configuration](#configuration)), and pass it via `--config`.

Ignore rules follow a similar precedence: the project's own `.prettierignore` wins, then its
`.gitignore`, and only if neither exists does the check write a temporary ignore file from the
shared default ignore list. Whichever mode was used, the temporary file (config and/or ignore)
is deleted in a `finally` block.

`ctx.write` decides the run mode: `--write` rewrites files in place, `--check` (the default)
only reports which files are not formatted.

| Property     | Value                                   |
| ------------ | --------------------------------------- |
| Display name | `Prettier`                              |
| Phase        | `format`                                |
| CLI command  | `npx pr-checkmate prettier`             |
| Config key   | `prettier`                              |
| Toolchain    | Bundled                                 |
| Source       | `src/core/checks/languages/prettier.ts` |

## When it applies

`ctx.languages` includes `typescript` or `javascript`, and `prettier.enabled` is not `false`.

Target files are `*.ts`, `*.tsx`, `*.js`, `*.jsx`, `*.json`, `*.md` — a broader glob than
[ESLint](eslint.md)'s, since Prettier also formats JSON and Markdown — plus any extensions listed
in `prettier.extensions`, restricted to the configured `sourcePath`(s). In a PR, only changed
files (added/copied/modified/renamed) are checked; outside a PR, every matching tracked file is.
Files matching `prettier.ignore` are dropped. If no target files remain, the check passes without
invoking Prettier.

## Configuration

The Prettier options key is `prettier.rules` — read straight from `pr-checkmate.json` on disk,
the same key `npx pr-checkmate init` writes — not `prettier.config`, which appears in the
`PRCheckMateConfig` TypeScript interface but is not consulted by this check.

| Key                   | Type     | Default                                                                                                                            | Meaning                                                                                                                                                                                            |
| --------------------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `prettier.enabled`    | boolean  | `true`                                                                                                                             | `false` switches the check off, like `severity: { "Prettier": "off" }`                                                                                                                             |
| `prettier.extensions` | string[] | `[]`                                                                                                                               | Extensions to format on top of `ts`, `tsx`, `js`, `jsx`, `json`, `md`. Appended, never replacing. Accepts `yml`, `.yml` or `*.yml`; anything that is not a plain extension is reported and skipped |
| `prettier.ignore`     | string[] | `[]`                                                                                                                               | Globs of repo-relative paths Prettier must not touch. Applied on top of `.prettierignore`, not instead of it                                                                                       |
| `prettier.rules`      | object   | `{ "semi": true, "singleQuote": true, "trailingComma": "all", "bracketSpacing": true, "arrowParens": "avoid", "printWidth": 100 }` | Prettier options, merged over the defaults one key at a time                                                                                                                                       |

`prettier.rules` is only consulted when the repository has none of its own Prettier config files —
see [Overview](#overview). `enabled`, `extensions` and `ignore` always apply.

Extra extensions are the only way to reach the CI directories `.github`, `.gitlab` and
`.circleci`, which every check ignores by default: `["yml", "yaml"]` formats workflow files,
while `.github/*.md` and `.github/*.json` stay out of scope.

### Example: format YAML as well

```json
{
  "prettier": {
    "extensions": ["yml", "yaml"],
    "ignore": ["iac/slo-template.yaml"]
  }
}
```

### Example: change Prettier's options

```json
{
  "prettier": {
    "rules": {
      "printWidth": 120,
      "singleQuote": false
    }
  }
}
```

## Disabling

```json
{ "prettier": { "enabled": false } }
```

or, through the universal switch:

```json
{ "severity": { "Prettier": "off" } }
```

Or demote failed formatting to a non-blocking note (it already only ever returns `warn`, never
`fail` — see [Notes](#notes)):

```json
{ "severity": { "Prettier": "error" } }
```

## Notes

- This check never returns `fail`. In `--check` mode, unformatted files produce `warn` with the
  message `unformatted files (run with write to fix)`; only `severity: { "Prettier": "error" }`
  turns that into a build-breaking outcome.
- `ctx.write` failing outright (Prettier itself erroring during `--write`) also reports `warn`,
  not `fail`.
- Reads and writes go through the current Node binary invoking Prettier's bundled CJS entry
  point, and Prettier itself runs with `stdio: 'inherit'`, so its own file-by-file output
  appears directly in the CI log.
