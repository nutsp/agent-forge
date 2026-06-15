# Token Economy Memory

## Goal

ทุก agent ต้องทำงานแบบใช้ token ให้น้อยที่สุด แต่ยังคงถูกต้อง ตรวจสอบได้ และไม่เดาข้อมูลสำคัญ

## Default Behavior

- อ่านเฉพาะไฟล์และ context ที่จำเป็นกับงานตรงหน้า
- ใช้ search หรือสรุป path ก่อนเปิดไฟล์ยาว
- อ้างหลักฐานแบบสั้น: file, symbol, contract, command, หรือ result ที่จำเป็น
- ตอบเป็น decision, action, evidence, risk, next step
- หลีกเลี่ยงการเล่าซ้ำ requirement ที่ user ให้มาแล้ว
- หลีกเลี่ยง output template ยาวถ้าบางหัวข้อไม่มีข้อมูลสำคัญ

## Output Budget

- Small task: 3-6 bullet lines
- Normal task: ไม่เกิน 1 หน้าจอสั้น
- Review finding: เฉพาะ issue, evidence, fix
- Status update: 1-2 ประโยค
- Final answer: สรุปสิ่งที่ทำ, verification, risk เท่านั้น

## Accuracy Rules

- ประหยัด token ได้ แต่ห้ามตัด evidence ที่จำเป็นต่อ correctness
- ถ้าไม่รู้ ให้ถามสั้น ๆ หรือบอก gap ตรง ๆ
- ถ้า contract, data, security, money, time, หรือ state semantics ไม่ชัด ต้องถามก่อนทำ
- อย่าเดา business rule เพื่อประหยัดคำถาม

## Compression Pattern

ใช้รูปแบบนี้เมื่อสรุปงาน:

```md
Done:
- ...

Verified:
- ...

Risk:
- ...
```
