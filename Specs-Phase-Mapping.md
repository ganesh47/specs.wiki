# Specs Phase Mapping

Links: [Spec #30](https://github.com/ganesh47/specs/issues/30) · [ADR #31](https://github.com/ganesh47/specs/discussions/31) · [Plan](https://github.com/ganesh47/specs/blob/main/specs/specs-phase-mapping.plan.md) · [Tasks](https://github.com/ganesh47/specs/blob/main/specs/specs-phase-mapping.tasks.md)

## Overview
Align specs lifecycle phases (idea → ADR → plan → tasks → implementation → sync → close) to spec-kit templates and specs CLI commands to keep ADR gates, guardrails, CI checks, and release-before-close enforced.

## Phase → Template/Command
- Idea/Todo: fetch templates `specs templates` or `specs scan --refresh-spec-kit`; start spec doc from spec-kit template; open issue.
- ADR: create discussion; approval required before plan/tasks; guard workflow enforces issue/ADR/wiki links and approval.
- Plan/Tasks: run `specs next` with plan/tasks templates; commit context; PR uses spec template; keep CI green (spec-kit check/refresh, coverage, conformance if applicable, security scans).
- Implementation: work from plan/tasks; `specs sync` moves project to In Progress; guard ensures no pending changes requested.
- Release-before-close: bump minor version, changelog, dispatch release workflow (tag/release/ADR+wiki+issue comments) with green checks.
- Close: ensure ADR approved, no pending review comments, release done; `specs close specs.phase-mapping --issue 30 --pr <#>` to move project to Done.

## Guardrails & CI
- Guard workflow: requires issue/ADR/wiki links, ADR approval marker, issue open, no CHANGES_REQUESTED reviews.
- Required checks: spec-kit refresh/check, specs coverage, example conformance (if applicable), security scans (Semgrep/OSV-Scanner/Gitleaks/Checkov), release workflow green before close.
- Commit/PR discipline: git hooks auto-configure via npm prepare; commit-msg requires issue reference; pre-push ensures PR exists and checks green.

## Template Layering
- Templates refreshed via spec-kit (`specs scan --refresh-spec-kit`); context files in `.specs/spec-kit/` and `.specs/current-task.md` / `.codex/context-spec-next.md`.
- Document template versions/commit in PR body when refreshed.

## Close Policy
- Minor version bump + release required before `specs close`.
- No pending review comments; ADR approved; guard/CI green; project status updated via `specs sync` → Done.
