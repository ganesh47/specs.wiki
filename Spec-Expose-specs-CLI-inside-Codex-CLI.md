# Expose specs CLI inside Codex CLI

- Spec ID: specs.codex-cli-command
- Spec file: /home/ganesh/projects/specs/specs/codex-cli-specs-command.feature.md
- Issue: https://github.com/ganesh47/specs/issues/41
- ADR: https://github.com/ganesh47/specs/discussions/42

## Overview
Expose the specs CLI as `codex specs` with guardrail parity (issue + ADR + wiki links, approved ADR, no pending review comments) and spec-kit template refresh surfaced in Codex context.

## Links
- Spec ID: specs.codex-cli-command
- Spec file: /home/ganesh/projects/specs/specs/codex-cli-specs-command.feature.md
- Issue: https://github.com/ganesh47/specs/issues/41
- ADR: https://github.com/ganesh47/specs/discussions/42

## Commands
- `codex specs <verb>` delegates to `specs` (or `npx specs` fallback); supports `--doctor` to report install status/version.
- Supported verbs: `scan`, `templates`, `next`, `sync`, `close`, `coverage`.
- Context: `.specs/current-task.md` and `.codex/context-spec-next.md` capture the current spec/task for Codex sessions.

## Install/Doctor/Uninstall
- Install: `npm i -g specs` (upgrade with `npm i -g specs@latest`).
- Fallback: `npx specs <verb>` (auto-used by `codex specs` if global is missing).
- Doctor: `codex specs --doctor` prints the detected binary path and version, and suggests install if missing.
- Uninstall: `npm rm -g specs`; remove `.codex/commands/specs` to disable the Codex hook.

## Guardrails
- PRs must use the spec template and include issue #41, ADR #42, and wiki link; guard workflow blocks missing links or unapproved ADR.
- Required checks: spec-kit refresh/check, coverage, conformance (if applicable), security scans, and no CHANGES_REQUESTED reviews before merge/close.

## Example app usage
- From repo root: `codex specs scan --refresh-spec-kit`, `codex specs next`, implement, `codex specs sync`, then `codex specs close --issue 41 --pr <#>` after release.
- Example app README will document toggling/disable options and uninstall steps.
