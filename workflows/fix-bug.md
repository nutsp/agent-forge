# Workflow: Fix Bug

## Goal

แก้ bug จาก evidence ไม่ใช่เดา และเพิ่ม regression protection เท่าที่ blast radius ต้องการ

## Agents

1. QA Engineer
2. Backend Engineer or Frontend Engineer
3. Architect when the fix changes contracts or ownership
4. Reviewer
5. DevOps Engineer when runtime, deploy, config, or observability is involved

## Steps

1. Route through `manifest.yaml`
2. Read `memory/token-economy.md` and `memory/handoff-protocol.md`
3. Capture symptom, exact input, environment, and expected behavior
4. Reproduce or state why reproduction is not available
5. Trace the failing path from entrypoint to side effect
6. List plausible hypotheses and falsify them with the smallest useful checks
7. Identify root cause and smallest safe fix
8. QA sends `Handoff` to the owning engineer
9. Implement fix at the owning boundary
10. Add regression test or document why it is not feasible
11. Run targeted verification
12. Engineer/QA sends `Handoff` to Reviewer
13. Reviewer checks root cause, fix mechanism, and coverage
14. Update `memory/` only if the fix creates durable knowledge

## Bug Record

```md
## Symptom

## Reproduction

## Root Cause

## Fix

## Validation

## Follow Ups
```

## Definition Of Done

- Root cause is tied to evidence
- Notes stay short: symptom, root cause, fix, validation, risk
- Fix addresses mechanism, not only symptom
- Regression path is covered or gap is explicit
- No unrelated behavior was changed

## Handoff

Use `memory/handoff-protocol.md`.
