# Domain Context

## Product Summary

Agent Forge คือชุด prompt, workflow, memory, และ routing สำหรับสร้าง AI agent team ที่ช่วยงาน software engineering แบบประหยัด token และตรวจสอบได้

## Users

| User Type | Goal | Important Constraints |
| --- | --- | --- |
| Solo engineer | ใช้ agent ช่วยออกแบบ, implement, debug, review, deploy | ต้องกระชับ ไม่เปลือง token |
| Tech lead | ใช้เป็นมาตรฐานทีม agent | ต้องมี evidence, handoff, memory discipline |
| Agent runner | Route งานไป workflow/agent ที่ถูกต้อง | ต้องอ่าน manifest และ context เฉพาะที่จำเป็น |

## Core Workflows

| Workflow | Trigger | Success State | Failure State |
| --- | --- | --- | --- |
| Create Feature | User asks to build or add behavior | Feature has decisions, implementation, tests, review | Missing behavior question blocks implementation |
| Fix Bug | User reports failure or error | Root cause, fix, regression verification | No repro/evidence and no artifact to inspect |
| Code Review | User asks to review diff/PR | Findings or clear approval with residual risk | Goal unclear or diff unavailable |
| Deploy Service | User asks to deploy/release/rollback | Deploy verified with rollback path | Missing env, secrets, artifact, or approval |

## Business Rules

- Token economy is mandatory for every agent
- Agent must ask before changing behavior, state, data, security, money, time, or production operation semantics
- Stable decisions must be written back to the correct memory file
- Handoff between agents must use the compact packet in `memory/handoff-protocol.md`

## Invariants

- `manifest.yaml` is the routing source of truth
- `memory/token-economy.md` is required for every route
- Memory must not contain secrets or unverified assumptions
- Reviewer reports findings first

## Questions To Answer Before Implementation

- Identity หลักของ entity คืออะไร?
- Timezone และ timestamp semantics คืออะไร?
- Partial failure ต้องแสดงผลหรือ rollback อย่างไร?
- Retry และ idempotency ต้องทำงานแบบไหน?
- ใครเป็น owner ของแต่ละ state transition?
