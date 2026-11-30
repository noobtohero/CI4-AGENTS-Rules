# CI4-AGENTS-Rules

> Opinionated CodeIgniter 4 rules for AI Agents and human contributors.

A collection of practical conventions, architecture guidelines, and development rules for CodeIgniter 4 projects using AI coding assistants.

🌐 Language:
[English](#english) | [ภาษาไทย](#ภาษาไทย)

---

# English

## Overview

CI4-AGENTS-Rules helps AI agents and developers produce consistent, maintainable, and framework-aligned code.

The project emphasizes:

- CodeIgniter 4 conventions first
- Generate first, customize second
- Clear separation of responsibilities
- Business logic inside Services
- Localization-ready development (EN/TH)
- Security by default
- Vendor-safe customization
- Minimal dependencies
- Reusable and testable code
- AI-friendly project structure
- Unix philosophy and single responsibility

---

## Core Principles

### Framework First

Always prefer built-in CodeIgniter 4 capabilities before introducing custom solutions or third-party packages.

### Generate First

Use framework generators whenever available.

Generate first, customize second.

### Service-Oriented Business Logic

Controllers should remain thin.

Business rules, workflows, transactions, and reusable operations belong in Services.

### Extension Over Modification

Never modify code inside `vendor/`.

Extend, adapt, configure, or integrate instead.

### Localization Ready

Every module should support multilingual development from day one.

### Security by Default

Validation, escaping, authorization checks, CSRF protection, and secure identifiers should be part of normal development practices.

---

## Usage

### 1. Install AGENTS.md

Copy `AGENTS.md` to the root of your CodeIgniter 4 project.

```text
project/
├── AGENTS.md
├── app/
├── public/
└── writable/
```

### 2. Create Rule Files

Create a dedicated rule directory.

```text
project/
├── AGENTS.md
└── .agents/
    └── rules/
        ├── architecture.md
        ├── database.md
        ├── validation.md
        ├── security.md
        ├── localization.md
        ├── testing.md
        ├── api.md
        ├── frontend.md
        └── tenancy.md
```

### 3. Add Project-Specific Rules

Keep project-wide conventions in `AGENTS.md`.

Move detailed implementation rules into `.agents/rules/*`.

### 4. Let AI Discover Rules

Before creating, modifying or deleting code, AI agents should:

1. Read `AGENTS.md`
2. Identify the affected area
3. Load the corresponding rule files
4. Apply all relevant rules before making changes

### Example

Task: Add a new Product API endpoint

Required rule files:

- AGENTS.md
- `.agents/rules/api.md`
- `.agents/rules/validation.md`
- `.agents/rules/security.md`
- `.agents/rules/testing.md`

### Recommended Workflow

```text
Read AGENTS.md
      ↓
Discover applicable rules
      ↓
Load rule files
      ↓
Analyze existing code
      ↓
Generate solution
      ↓
Validate against rules
      ↓
Implement changes
```

---

## Rule Structure

```text
AGENTS.md
└── .agents/
    └── rules/
        ├── architecture.md
        ├── api.md
        ├── database.md
        ├── frontend.md
        ├── localization.md
        ├── security.md
        ├── tenancy.md
        ├── testing.md
        └── validation.md
```

### AGENTS.md

Project-wide rules and rule discovery entry point.

### .agents/rules/*

Detailed implementation rules organized by domain.

Agents should load only the rules relevant to the current task.

---

## Suitable For

- CodeIgniter 4 SaaS platforms
- Multi-tenant applications
- Enterprise systems
- Business applications
- AI-assisted development workflows

---

## Project Goals

- Reduce architectural drift
- Keep code consistent
- Improve maintainability
- Improve AI coding quality
- Reduce duplicated logic
- Simplify onboarding
- Preserve framework conventions

---

# ภาษาไทย

## เกี่ยวกับโปรเจกต์

CI4-AGENTS-Rules คือชุดกฎ แนวทางการออกแบบ และมาตรฐานการพัฒนาสำหรับโปรเจกต์ CodeIgniter 4 ที่ใช้งานร่วมกับ AI Agent และ AI Coding Assistant

มีเป้าหมายเพื่อช่วยให้นักพัฒนาและ AI สร้างโค้ดที่มีรูปแบบสอดคล้องกัน ดูแลรักษาง่าย และเป็นไปตามแนวทางของ Framework มากที่สุด

---

## หลักการสำคัญ

### Framework มาก่อน

เลือกใช้ความสามารถที่มีอยู่ใน CodeIgniter 4 ก่อนสร้างโซลูชันใหม่หรือเพิ่ม Package ภายนอก

### Generate First

หาก Framework มี Generator ให้ใช้ Generator ก่อนแล้วค่อยปรับแต่ง

Generate first, customize second.

### Business Logic อยู่ใน Service

Controller ควรมีหน้าที่รับ Request และส่ง Response เท่านั้น

Business Logic, Workflow และ Transaction ควรอยู่ใน Service

### Extension Over Modification

ห้ามแก้ไขโค้ดภายใน `vendor/`

ให้ต่อยอดด้วย Extension, Adapter, Event หรือ Configuration แทน

### Localization Ready

ทุก Module ควรรองรับหลายภาษาได้ตั้งแต่เริ่มต้น

### Security by Default

Validation, Escaping, Authorization, CSRF และ Secure Identifier ควรถูกนำมาใช้เป็นมาตรฐาน ไม่ใช่เป็นสิ่งที่เพิ่มภายหลัง

---

## การใช้งาน

### 1. ติดตั้ง AGENTS.md

คัดลอกไฟล์ `AGENTS.md` ไปไว้ที่ Root ของโปรเจกต์

```text
project/
├── AGENTS.md
├── app/
├── public/
└── writable/
```

### 2. สร้างโฟลเดอร์กฎ

```text
project/
├── AGENTS.md
└── .agents/
    └── rules/
        ├── architecture.md
        ├── database.md
        ├── validation.md
        ├── security.md
        ├── localization.md
        ├── testing.md
        ├── api.md
        ├── frontend.md
        └── tenancy.md
```

### 3. เพิ่มกฎเฉพาะโปรเจกต์

- เก็บกฎระดับโปรเจกต์ไว้ใน `AGENTS.md`
- เก็บกฎเฉพาะด้านไว้ใน `.agents/rules/*`

### 4. วิธีทำงานของ AI Agent

ก่อนสร้าง แก้ไข หรือลบโค้ด

AI Agent ควร:

1. อ่าน `AGENTS.md`
2. ระบุส่วนที่ได้รับผลกระทบ
3. โหลดไฟล์กฎที่เกี่ยวข้อง
4. ปฏิบัติตามกฎทั้งหมดก่อนแก้ไขโค้ด

### ตัวอย่าง

งาน: เพิ่ม Product API

AI ควรอ่าน

- AGENTS.md
- `.agents/rules/api.md`
- `.agents/rules/validation.md`
- `.agents/rules/security.md`
- `.agents/rules/testing.md`

### Workflow ที่แนะนำ

```text
อ่าน AGENTS.md
      ↓
ค้นหากฎที่เกี่ยวข้อง
      ↓
โหลดไฟล์กฎ
      ↓
วิเคราะห์โค้ดเดิม
      ↓
ออกแบบวิธีแก้
      ↓
ตรวจสอบกับกฎ
      ↓
แก้ไขโค้ด
```

---

## โครงสร้างกฎ

```text
AGENTS.md
└── .agents/
    └── rules/
        ├── architecture.md
        ├── api.md
        ├── database.md
        ├── frontend.md
        ├── localization.md
        ├── security.md
        ├── tenancy.md
        ├── testing.md
        └── validation.md
```

### AGENTS.md

เป็นจุดเริ่มต้นและสารบัญหลักสำหรับค้นหากฎทั้งหมดของโปรเจกต์

### .agents/rules/*

ใช้เก็บกฎเฉพาะด้านเพื่อให้ AI และนักพัฒนาเข้าถึงเฉพาะส่วนที่เกี่ยวข้องกับงานที่กำลังทำ

---

## เหมาะสำหรับ

- SaaS บน CodeIgniter 4
- Multi-Tenant Application
- ระบบบริหารจัดการภายในองค์กร
- ระบบธุรกิจ
- โปรเจกต์ที่ใช้ AI ช่วยพัฒนา

---

## เป้าหมาย

- ลดความผิดเพี้ยนของ Architecture
- ทำให้โค้ดมีมาตรฐานเดียวกัน
- ดูแลรักษาง่าย
- เพิ่มคุณภาพผลลัพธ์จาก AI
- ลดการเขียน Logic ซ้ำ
- ลดเวลา Onboarding
- รักษา Convention ของ Framework

---

## License

MIT License