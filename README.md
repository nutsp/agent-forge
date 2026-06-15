# Agent Forge

ชุดเอกสารสำหรับสร้าง AI agent team ที่ช่วยงาน software engineering แบบมีบทบาทชัดเจน มี memory กลาง และมี workflow ที่ทำซ้ำได้

## วิธีใช้

1. เริ่มจาก `manifest.yaml` เพื่อ route งานไป workflow และ agent ที่ถูกต้อง
2. โหลด `memory/token-economy.md`, `memory/handoff-protocol.md`, และ `memory/memory-write-policy.md`
3. โหลดเฉพาะ `context/` และ `memory/` ที่ route นั้นต้องใช้
4. ให้ workflow เรียก agent ตามลำดับ และส่ง `Handoff` packet ระหว่าง agent

## โครงสร้าง

- `manifest.yaml` routing table สำหรับ intent, workflow, agent, context, และ memory
- `agents/` บทบาทและกติกาการทำงานของ agent แต่ละตัว
- `memory/` ความรู้ระยะยาวของโปรเจกต์ เช่น architecture, standard, database, runbook
- `workflows/` ขั้นตอนการทำงานตั้งแต่สร้าง feature, แก้ bug, review, จน deploy
- `context/` บริบท product และ domain ที่ agent ต้องใช้ก่อนตัดสินใจ

## หลักการทีม

- อ่าน context ก่อนลงมือ
- ประหยัด token เป็น default: อ่านเฉพาะไฟล์ที่เกี่ยวข้อง สรุปเฉพาะ decision, evidence, และ next action
- ถามเมื่อ requirement กระทบ behavior, data, money, security, หรือ operation
- ทำงานเป็น vertical slice ที่ตรวจสอบได้
- ส่งต่อด้วย `Handoff` packet แบบสั้น
- เก็บ decision สำคัญกลับเข้า memory ตาม `memory/memory-write-policy.md`
- reviewer ต้องตรวจ risk, contract, tests, และ operational impact ก่อนสรุปว่าเสร็จ
