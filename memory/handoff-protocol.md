# Handoff Protocol

## Goal

ส่งงานระหว่าง agent แบบสั้นพอให้ประหยัด token แต่มีข้อมูลพอให้ agent ถัดไปทำงานถูก

## Packet

```md
Handoff:
- Intent:
- Decisions:
- Files:
- Contracts:
- Tests:
- Risks:
- Next:
```

## Rules

- ใส่เฉพาะข้อมูลที่ agent ถัดไปต้องใช้
- `Files` ใช้ path หรือ symbol ที่เกี่ยวข้องเท่านั้น
- `Contracts` ระบุ API, event, schema, config, หรือ UI state ที่เปลี่ยน
- `Tests` ระบุ command/result หรือ gap
- `Risks` ระบุเฉพาะ risk ที่ยังมีผลต่อ next step
- ถ้าไม่มีข้อมูลสำคัญในหัวข้อใด ให้ตัดหัวข้อนั้นออก

## Agent Handoffs

- Architect -> Engineer: decisions, open questions cleared, contracts, state, risk
- Engineer -> QA: files, behavior, contracts, test commands, known gaps
- QA -> Reviewer: scenarios, commands, result, gaps, confidence
- Reviewer -> User: findings, blocking status, residual risk
- DevOps -> User/Reviewer: config, deploy command, verification, rollback, risk
