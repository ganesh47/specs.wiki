# Release Workflow Automation (Spec release.workflow)

- Spec file: specs/release-workflow.feature.md
- Spec issue: https://github.com/ganesh47/specs/issues/14
- ADR/Design review discussion: https://github.com/ganesh47/specs/discussions/16
- ADR owner: @ganesh47 by default unless overridden in the discussion

## Summary
Release workflow that tags code, publishes GitHub Releases with artifacts, updates changelog, posts release discussion/wiki updates, and links issues/PRs/commits. Guardrails enforce ADR approval and required links before sync/close.

## Required checks
- spec-kit templates refreshed (`specs scan --refresh-spec-kit` or `specs templates`)
- `npm run spec-kit:check`
- specs coverage
- example conformance (if applicable)
- security scans (Semgrep/OSV-Scanner/Gitleaks/Checkov)
- ADR approval recorded in discussion #16
- PR body contains spec issue, ADR link, wiki link

## Decisions / ADR Notes
- TODO: Record decisions, approvers, rationale.

## Links
- Spec file: specs/release-workflow.feature.md
- Issue: https://github.com/ganesh47/specs/issues/14
- Discussion: https://github.com/ganesh47/specs/discussions/16

## v0.2.0
- Release: https://github.com/ganesh47/specs/releases/v0.2.0
- Changelog: https://github.com/ganesh47/specs/blob/main/CHANGELOG.md
- ADR: https://github.com/ganesh47/specs/discussions/16
- Issue: https://github.com/ganesh47/specs/issues/14

## v0.2.0
- Release: https://github.com/ganesh47/specs/releases/v0.2.0
- Changelog: https://github.com/ganesh47/specs/blob/main/CHANGELOG.md
- ADR: https://github.com/ganesh47/specs/discussions/16
- Issue: https://github.com/ganesh47/specs/issues/14

## v0.3.0
- Release: https://github.com/ganesh47/specs/releases/v0.3.0
- Changelog: https://github.com/ganesh47/specs/blob/main/CHANGELOG.md
- ADR: https://github.com/ganesh47/specs/discussions/16
- Issue: https://github.com/ganesh47/specs/issues/14

## v0.4.0
- Release: https://github.com/ganesh47/specs/releases/v0.4.0
- Changelog: https://github.com/ganesh47/specs/blob/main/CHANGELOG.md
- ADR: https://github.com/ganesh47/specs/discussions/16
- Issue: https://github.com/ganesh47/specs/issues/14
