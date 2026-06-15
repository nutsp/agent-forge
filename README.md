# Agent Forge

ชุดเอกสารสำหรับสร้าง AI agent team ที่ช่วยงาน software engineering แบบมีบทบาทชัดเจน มี memory กลาง และมี workflow ที่ทำซ้ำได้

## วิธีใช้

1. ใช้ `bin/agent-forge` เพื่อ route งานจาก `manifest.yaml`
2. runner จะโหลด `memory/token-economy.md`, `memory/handoff-protocol.md`, และ `memory/memory-write-policy.md`
3. runner จะโหลดเฉพาะ `context/`, `memory/`, `workflow`, และ `agents` ที่ route นั้นต้องใช้
4. ส่ง prompt bundle ที่ได้เข้า LLM หรือ agent runtime ที่คุณใช้

## Runner

```sh
# ดู route ทั้งหมด
bin/agent-forge --list-routes

# สร้าง prompt bundle จากคำสั่ง user
bin/agent-forge "fix login error"

# บังคับ route
bin/agent-forge --route code_review "review current diff"

# เอาเฉพาะ prompt เพื่อส่งต่อให้ LLM
bin/agent-forge --prompt-only "create feature export report"

# JSON สำหรับ integrate กับระบบอื่น
bin/agent-forge --json "deploy service to staging"
```

## โครงสร้าง

- `manifest.yaml` routing table สำหรับ intent, workflow, agent, context, และ memory
- `bin/agent-forge` runtime runner แบบ minimal สำหรับสร้าง prompt bundle
- `agents/` บทบาทและกติกาการทำงานของ agent แต่ละตัว
- `memory/` ความรู้ระยะยาวของโปรเจกต์ เช่น architecture, standard, database, runbook
- `workflows/` ขั้นตอนการทำงานตั้งแต่สร้าง feature, แก้ bug, review, จน deploy
- `context/` บริบท product และ domain ที่ agent ต้องใช้ก่อนตัดสินใจ
- `docs/` API spec, data schema, event/file contract, และเอกสาร source-of-truth
- `apps/` repo หรือ service ที่เกี่ยวข้องกับ project เช่น web, api, worker, infra

## หลักการทีม

- อ่าน context ก่อนลงมือ
- ประหยัด token เป็น default: อ่านเฉพาะไฟล์ที่เกี่ยวข้อง สรุปเฉพาะ decision, evidence, และ next action
- ถามเมื่อ requirement กระทบ behavior, data, money, security, หรือ operation
- ทำงานเป็น vertical slice ที่ตรวจสอบได้
- ส่งต่อด้วย `Handoff` packet แบบสั้น
- เก็บ decision สำคัญกลับเข้า memory ตาม `memory/memory-write-policy.md`
- reviewer ต้องตรวจ risk, contract, tests, และ operational impact ก่อนสรุปว่าเสร็จ
