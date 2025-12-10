# DevSecOps Workflow Isolation (Spec devsecops.workflow-isolation)

- Spec file: specs/devsecops-workflow-isolation.feature.md
- Spec issue: https://github.com/ganesh47/specs/issues/9
- ADR/Design review discussion: https://github.com/ganesh47/specs/discussions/11

## Summary
Spec lifecycle enforcing DevSecOps isolation per spec_id with ADR gate, required CI checks (spec-kit availability, coverage, conformance, security scans), and GitHub automation (issues/projects/discussions/wiki).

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
