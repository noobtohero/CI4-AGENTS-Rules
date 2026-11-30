# CI4-AGENTS-Rules

> Opinionated CodeIgniter 4 rules for AI Agents and human contributors.

A collection of practical conventions, architecture guidelines, and development rules for CodeIgniter 4 projects using AI coding assistants.

Business owners describe the business in `domain.md`.

AI agents use `domain.md`, `AGENTS.md` and project rules to design and implement software.

🌐 Language:
[English](#english) | [ภาษาไทย](#ภาษาไทย)

---

# English

## Overview

CI4-AGENTS-Rules helps AI agents and developers produce consistent, maintainable and framework-aligned code.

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

## Quick Start

### For Business Owners

You do not need programming knowledge.

Describe your business in `domain.md`.

Focus on:

- What problem the system solves
- Who uses the system
- How the business works
- Business rules
- Important restrictions
- Reports you need

The AI agent will use this information together with the project rules to design and implement the software.

### For AI Agents

Before creating or modifying code:

1. Read `AGENTS.md`
2. Read `domain.md`
3. Identify affected areas
4. Load relevant files from `.agents/rules/`
5. Follow all applicable rules
6. Implement the solution

---

## Installation

### Project Structure

```text
project/
├── AGENTS.md
├── domain.md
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

Project-wide architecture and coding rules.

### domain.md

Business knowledge and business requirements.

### .agents/rules/*

Detailed implementation rules organized by topic.

---

## Recommended Workflow

```text
Business Owner
      ↓
Describe business in domain.md
      ↓
AI reads domain.md
      ↓
AI reads AGENTS.md
      ↓
AI discovers project rules
      ↓
AI designs solution
      ↓
AI writes code
```

---

## Suitable For

- CodeIgniter 4 SaaS platforms
- Multi-tenant applications
- Enterprise systems
- Business applications
- AI-assisted development workflows

---

## Goals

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

เจ้าของกิจการเป็นผู้ให้ข้อมูลทางธุรกิจผ่านไฟล์ `domain.md`

AI จะใช้ข้อมูลจาก `domain.md`, `AGENTS.md` และกฎต่าง ๆ ของโปรเจกต์ในการออกแบบและพัฒนาระบบ

---

## เริ่มต้นอย่างรวดเร็ว

### สำหรับเจ้าของกิจการ

คุณไม่จำเป็นต้องมีความรู้ด้านการเขียนโปรแกรม

เพียงอธิบายธุรกิจของคุณในไฟล์ `domain.md`

โดยเน้น:

- ระบบถูกสร้างขึ้นเพื่อแก้ปัญหาอะไร
- ใครเป็นผู้ใช้งาน
- ธุรกิจทำงานอย่างไร
- มีกฎทางธุรกิจอะไรบ้าง
- มีข้อจำกัดสำคัญอะไรบ้าง
- ต้องการรายงานอะไร

AI จะนำข้อมูลเหล่านี้ไปใช้ในการออกแบบและพัฒนาระบบ

### สำหรับ AI Agent

ก่อนสร้างหรือแก้ไขโค้ด

1. อ่าน `AGENTS.md`
2. อ่าน `domain.md`
3. ระบุส่วนที่ได้รับผลกระทบ
4. โหลดไฟล์กฎที่เกี่ยวข้อง
5. ปฏิบัติตามกฎทั้งหมด
6. ดำเนินการแก้ไข

---

## การติดตั้ง

### โครงสร้างโปรเจกต์

```text
project/
├── AGENTS.md
├── domain.md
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

เก็บกฎกลางของโปรเจกต์ เช่น Architecture, Coding Standard และแนวทางการพัฒนา

### domain.md

เก็บข้อมูลทางธุรกิจ ความต้องการ และกฎทางธุรกิจของระบบ

### .agents/rules/*

เก็บกฎเฉพาะด้านเพื่อให้ AI โหลดเฉพาะส่วนที่เกี่ยวข้องกับงาน

---

## Workflow ที่แนะนำ

```text
เจ้าของกิจการ
      ↓
เขียน domain.md
      ↓
AI อ่าน domain.md
      ↓
AI อ่าน AGENTS.md
      ↓
AI ค้นหากฎที่เกี่ยวข้อง
      ↓
AI ออกแบบระบบ
      ↓
AI สร้างโค้ด
```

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