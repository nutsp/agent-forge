# Apps Index

## Purpose

เก็บรายการ repo/app/service ที่เกี่ยวข้องกับ project เช่น web, api, worker, gateway, mobile, infra

## Loading Rule

- Agent โหลด `apps/index.md` ก่อนเลือก repo/app ที่ต้อง inspect
- อย่าโหลดหลาย repo ถ้างานแตะ repo เดียว
- ใช้ path ในตารางนี้เป็น entrypoint แล้วค่อยอ่าน README, package config, runbook, tests, หรือ source ที่เกี่ยวข้อง

## Apps

| App | Type | Path | Purpose | Run/Test | Status |
| --- | --- | --- | --- | --- | --- |
| web | Frontend | `apps/web/` | Target project web app | Add when repo exists | Placeholder |
| api | Backend API | `apps/api/` | Target project API service | Add when repo exists | Placeholder |
| service | Backend service | `apps/service/` | Other service/worker | Add when repo exists | Placeholder |
| infra | Infrastructure | `apps/infra/` | Deployment and IaC | Add when repo exists | Placeholder |

## Add App Checklist

- App name and type
- Local path
- Main runtime/language
- Install/run/test commands
- API/schema docs it owns
- Deployment owner or pipeline
