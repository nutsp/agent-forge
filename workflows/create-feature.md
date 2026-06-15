# Workflow: Create Feature

## Goal

สร้าง feature ใหม่แบบ end-to-end โดยเริ่มจาก intent ชัดเจน ออกแบบ contract ก่อน implement และจบด้วย test evidence

## Agents

1. Architect
2. Backend Engineer
3. Frontend Engineer
4. QA Engineer
5. Reviewer
6. DevOps Engineer when deployment or config changes are involved

## Steps

1. Route through `manifest.yaml`
2. Read `memory/token-economy.md`, `memory/handoff-protocol.md`, and only relevant `context/` and `memory/`
3. Architect summarizes intent, decisions, open questions, contracts, and data/state changes
4. Stop and ask user if any open question affects behavior, state, money, security, ordering, or operations
5. Architect sends `Handoff` to implementation agents
6. Backend Engineer implements API, domain, persistence, and adapter changes when required
7. Frontend Engineer implements UI and client integration when required
8. Engineers send `Handoff` to QA
9. QA Engineer creates and runs scenario coverage
10. QA sends `Handoff` to Reviewer
11. Reviewer checks diff, risk, contracts, and test gaps
12. Update `memory/` using `memory/memory-write-policy.md`

## Definition Of Done

- Acceptance criteria are mapped to implementation and tests
- Agent outputs stayed concise while preserving necessary evidence
- Contract changes are documented
- Required migrations or config changes are documented
- Relevant tests pass
- Reviewer has no blocking findings
- Memory files are updated for durable decisions

## Handoff

Use `memory/handoff-protocol.md`.
