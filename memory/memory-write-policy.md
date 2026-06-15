# Memory Write Policy

## Goal

บันทึกเฉพาะความรู้ที่ควรอยู่ข้าม session ไม่ใช่สรุป chat หรือรายละเอียดชั่วคราว

## Write When

- Architecture decision เปลี่ยนหรือถูกยืนยัน
- Coding standard ใหม่ใช้ซ้ำได้
- Database schema, migration rule, หรือ data invariant เปลี่ยน
- Run/test/deploy command เปลี่ยน
- Operational runbook, rollback, health check, หรือ incident lesson เปลี่ยน
- Domain term, business rule, หรือ workflow สำคัญถูกยืนยัน

## Do Not Write

- ความเห็นชั่วคราว
- log ยาว
- full diff
- planning ที่ยังไม่ตัดสินใจ
- assumption ที่กระทบ behavior
- secret, credential, token, private key

## Target Files

- `memory/architecture.md`: boundaries, diagrams, decision log
- `memory/coding-standard.md`: reusable engineering rules
- `memory/database-design.md`: schema, migration, data invariants
- `memory/runbook.md`: commands, deployment, health, incident notes
- `context/domain.md`: business rules, users, workflows, invariants
- `context/tech-stack.md`: stack, versions, commands, constraints
- `context/glossary.md`: stable project terms

## Write Format

```md
| YYYY-MM-DD | Decision | Reason | Impact |
```

For non-table sections, write 1-3 concise bullets with source or evidence.
