# HMCPS — Hai Minh Construction Payroll System

> **Capstone Project (ISP490 — Group 4, FPT University)**  
> Unified web-based attendance, timesheet closing, 2026 Vietnam payroll, and project labor cost allocation platform built for **Hai Minh Construction**.

*Forked from team upstream repository [tuanda-dot/ISP490-G4](https://github.com/tuanda-dot/ISP490-G4) to showcase on portfolio & CV.*

---

## Key Capabilities

1. **Hybrid Attendance & Anti-Fraud Verification**
   - **Head Office:** Browser-based 128-D AI Face ID (`face-api.js`) with liveness detection + GPS verification.
   - **Construction Sites:** GPS Geofence (Haversine formula, 50–5,000 m radius) + daily 6-digit dynamic OTP + surprise 10-minute mid-shift roll call.
2. **Requests & 3-Step Timesheet Lock**
   - Multi-tier approval workflows for leave, attendance explanations, and overtime (enforcing statutory caps and 150% / 200% / 300% + night-shift multipliers).
   - Controlled monthly timesheet closing: **Site Manager confirmation (L1) → HR Staff consolidation (L2) → HR Manager final lock (L3)**.
3. **2026 Vietnam Payroll Engine & Circular 200 Costing**
   - 8-block `BigDecimal` payroll calculation supporting SI Law 2024 contribution splits and 2026 5-bracket progressive Personal Income Tax (PIT).
   - Automatic per-project labor cost allocation (**TK 622 / 627 / 642**) with double-entry journal export (**MISA AMIS / FAST** CSV) and **VCB/BIDV** bank payout Excel export.
4. **9-Role RBAC, Segregation of Duties & E-Payslips**
   - Enforces strict role separation (`Director`, `HR Manager`, `HR Staff`, `Chief Accountant`, `Payroll Accountant`, `Site Manager`, `Site Engineer`, `Office Staff`, `System Admin`) and maker-checker rules with immutable Audit Logs.
   - **AES-128** password-encrypted PDF E-Payslips protected by each employee's personal 6-digit PIN.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Java 17, Spring Boot 3.2.5, Spring Security (JWT + RBAC/SoD), Spring Data JPA / Hibernate, OpenPDF |
| **Frontend** | React 19, TypeScript, Vite, Recharts, Leaflet + OpenStreetMap / Nominatim, face-api.js, Lucide React |
| **Database** | PostgreSQL 17 (34 tables) / H2 Dev Profile |
| **Testing & QA** | JUnit 5, Mockito, Postman, Chrome DevTools, 3-Round QA (768 test cases across UT / IT / ST-FR / ST-NFR / UAT) |

---

## Quality Assurance Summary

| Test Level | Scope | Total TCs | Final Result |
| :--- | :--- | :---: | :---: |
| **Unit Test** | 23 backend/controller modules (`M01–M23`) | 417 | 100% Passed |
| **Integration Test** | 29 UI screens + 12 RBAC/SoD security cases | 210 | 100% Passed |
| **System Test (FR)** | End-to-end workflows (`BF-00` – `BF-10`) | 95 | 100% Passed |
| **System Test (NFR)** | 16 Security/SoD + 10 Performance (`≤ 2.0s`) | 26 | 100% Passed |
| **UAT** | 20 role-based business scenarios (`SC-01` – `SC-20`) | 20 | 100% Passed |
| **Total** | **128 defects logged & resolved across 3 rounds** | **768** | **0 Open Defects** |

---

## Project Structure

```text
ISP490-G4/
├── backend/       # Spring Boot 3.2.5 REST API, Security/JWT/SoD, Payroll Engine & JUnit tests
├── frontend/      # React 19 + TypeScript SPA, GIS maps, Face ID kiosk & responsive portals
└── database/      # Relational schema & SQL migrations
```

---

## Team Members (Group 4 — ISP490_G4)

| No. | Full Name | GitHub Profile |
| :---: | :--- | :--- |
| 1 | **Lê Phương Hà** *(Leader)* | [@lephuonghaha](https://github.com/lephuonghaha) |
| 2 | Đinh Anh Tuấn | [@tuanda-dot](https://github.com/tuanda-dot) |
| 3 | Nguyễn Lương Gia Phát | [@GiaPhat0989](https://github.com/GiaPhat0989) |
| 4 | Nguyễn Huy Thịnh | [@Thinh-XD](https://github.com/Thinh-XD) |
| 5 | Nguyễn Trường Giang | [@Giang285](https://github.com/Giang285) |

*Supervisor: Nguyễn Văn An (FPT University)*
