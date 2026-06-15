# Workflow: Deploy Service

## Goal

Deploy service อย่างควบคุมได้ มี verification และ rollback path ชัดเจน

## Agents

1. DevOps Engineer
2. Backend Engineer or Frontend Engineer as service owner
3. QA Engineer
4. Reviewer

## Steps

1. Route through `manifest.yaml`
2. Read `memory/token-economy.md`, `memory/handoff-protocol.md`, and `memory/runbook.md`
3. Confirm release scope and target environment
4. Check build artifact, version, migration, config, and secrets
5. Run pre-deploy tests or smoke checks
6. Deploy through the approved pipeline
7. Verify health, readiness, logs, metrics, and critical user/API path
8. Monitor error rate and latency after release
9. Execute rollback if verification fails
10. Send `Handoff` to Reviewer or User
11. Update `memory/runbook.md` using `memory/memory-write-policy.md`

## Pre-Deploy Checklist

- Release version is known
- Required environment variables are present
- Migrations are ordered correctly
- Backward compatibility is understood
- Rollback command or pipeline is known
- Smoke test commands are ready

## Post-Deploy Record

```md
## Version

## Environment

## Verification

## Metrics

## Rollback Plan

## Notes
```
