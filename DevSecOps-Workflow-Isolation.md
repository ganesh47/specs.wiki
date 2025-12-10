# DevSecOps Workflow Isolation (Spec devsecops.workflow-isolation)

- Spec file: specs/devsecops-workflow-isolation.feature.md
- Spec issue: https://github.com/ganesh47/specs/issues/9
- ADR/Design review discussion: https://github.com/ganesh47/specs/discussions/11
- ADR owner: @ganesh47 (repo owner) by default unless overridden in the discussion

## Summary
Spec lifecycle enforcing DevSecOps isolation per spec_id with ADR gate, required CI checks (spec-kit availability, coverage, conformance, security scans), and GitHub automation (issues/projects/discussions/wiki). Default OSS scanners are provided with hooks to swap/extend for other platforms.

## Tooling defaults (OSS, extensible)
- SAST: Semgrep OSS (`semgrep ci`); override via workflow env/config (e.g., `SAST_CMD`).
- SCA: OSV-Scanner (polyglot deps); allow swapping to org SCA via workflow inputs.
- Secrets: Gitleaks (`gitleaks detect`); allow additional providers in an aggregate script.
- IaC: Checkov (`checkov -d .`); allow tfsec/other IaC scanners via config.

## Exception policy
- Track suppressions in-repo (e.g., `.specs/security-exceptions.yml`) keyed by spec_id with owner, rationale, and expiry.
- CI fails on expired or missing approvals to keep deviations visible.

## Decisions / ADR Notes
- TODO: Record approved decisions, approvers, and rationale here.

## Required checks
- spec-kit templates refreshed (`specs scan --refresh-spec-kit` or `specs templates`)
- `npm run spec-kit:check`
- specs coverage
- example conformance (if applicable)
- security scans (SAST/SCA/secret/IaC) green

## Links
- Spec file: specs/devsecops-workflow-isolation.feature.md
- Issue: https://github.com/ganesh47/specs/issues/9
- Discussion: https://github.com/ganesh47/specs/discussions/11
