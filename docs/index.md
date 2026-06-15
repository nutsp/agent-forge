# Docs Index

## Purpose

เก็บเอกสาร source-of-truth ของ target project เช่น API spec, data schema, integration contract, และ architecture note

## Structure

- `docs/api/` API specs เช่น OpenAPI, endpoint contract, request/response examples
- `docs/schema/` data schema เช่น database schema, ERD, event schema, file schema

## Loading Rule

- Agent โหลด `docs/index.md` ก่อนเสมอเมื่อ route ต้องแตะ API, contract, schema, หรือ integration
- โหลด spec เฉพาะไฟล์ที่เกี่ยวข้องกับงานนั้นเท่านั้น
- ถ้า docs ขัดกับ code/schema จริง ให้บันทึก gap และตรวจ source-of-truth จาก repo ใน `apps/`

## Current Docs

| Path | Purpose | Owner | Status |
| --- | --- | --- | --- |
| `docs/api/README.md` | API spec guide | Agent Forge | Template |
| `docs/schema/README.md` | Data schema guide | Agent Forge | Template |
