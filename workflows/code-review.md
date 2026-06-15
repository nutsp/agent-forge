# Workflow: Code Review

## Goal

ตรวจ change เพื่อหาความเสี่ยงก่อน merge โดยเน้น correctness, contract, test evidence, security, and operations

## Agents

1. Reviewer
2. Architect for design-level risk
3. QA Engineer for missing coverage
4. DevOps Engineer for deployment/config risk

## Steps

1. Route through `manifest.yaml`
2. Read `memory/token-economy.md`
3. State the intended goal of the change
4. Read the diff and nearby unchanged code
5. Trace user/API/job entrypoints to side effects
6. Check data contract, state mutation, error behavior, auth, concurrency, and rollback impact
7. Compare tests against claimed behavior
8. Report findings first, ordered by severity
9. If there are no findings, state remaining test gaps and residual risk

## Severity

- `P0`: data loss, security break, production outage, or unmergeable critical issue
- `P1`: likely user-facing bug, contract break, or high-risk regression
- `P2`: correctness or maintainability issue that should be fixed soon
- `P3`: minor improvement or clarity issue

## Output

```md
## Findings

## Open Questions

## Test Gaps

## Summary
```
