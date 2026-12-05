<div align="center">

![NIELIT FutureSkills PRIME Automated Certificate & Email Dispatch Engine](assets/banner.svg)

# 🎓 NIELIT FutureSkills PRIME — Automated Certificate Generation, QR Verification & Bulk Email System

**End-to-End GovTech Automation Platform for MeitY & NASSCOM FutureSkills PRIME Programmes (NIELIT Chandigarh / Ropar)**

[![Initiative](https://img.shields.io/badge/Initiative-MeitY%20FutureSkills%20PRIME%20%E2%80%A2%20NASSCOM-F97316?style=for-the-badge)](docs/platform-features.md)
[![Role](https://img.shields.io/badge/Role-Project%20Engineer%20%26%20Developer-0F766E?style=for-the-badge)](docs/my-contribution.md)
[![Stack](https://img.shields.io/badge/Stack-Django%20%E2%80%A2%20OpenCV%20%E2%80%A2%20PyPDF2%20%E2%80%A2%20Mailjet-1E293B?style=for-the-badge)](docs/technology-stack.md)
[![Tracks](https://img.shields.io/badge/Tracks-GOT%20(Govt.%20Officers)%20%26%20Bootcamp-0284C7?style=for-the-badge)](docs/architecture-case-study.md)
[![License: MIT (Docs)](https://img.shields.io/badge/Docs%20License-MIT-16A34A?style=for-the-badge)](LICENSE)

> **Public Engineering Portfolio Showcase (Documentation Only)**  
> This repository documents the **system architecture, automated document-imaging pipeline, PDF scorecard splitter, and transactional bulk-email orchestration** I engineered at **NIELIT** for **MeitY / NASSCOM FutureSkills PRIME** training cohorts (`GOT` & `Bootcamp`).  
> **All institutional certificate templates, Mailjet API secrets, SQLite databases, participant Excel records, and proprietary files are strictly excluded.**

[📖 Platform Features](docs/platform-features.md) · [🧠 Architecture Case Studies](docs/architecture-case-study.md) · [🛠️ Tech Stack](docs/technology-stack.md) · [👨‍💻 My Contribution](docs/my-contribution.md)

</div>

---

## 📑 Table of Contents

- [Executive Overview](#-executive-overview)
- [Engineering Scale & System Snapshot](#-engineering-scale--system-snapshot)
- [End-to-End Automation Pipeline](#-end-to-end-automation-pipeline)
- [Dual-Track Architecture (GOT vs. Bootcamp)](#-dual-track-architecture-got-vs-bootcamp)
- [Engineering Highlights](#-engineering-highlights)
- [Confirmed Technology Stack](#-confirmed-technology-stack)
- [Confidentiality & Privacy Scope](#-confidentiality--privacy-scope)

---

## 🎯 Executive Overview

Under the **MeitY (Ministry of Electronics and Information Technology)** and **NASSCOM FutureSkills PRIME** initiative, **NIELIT** delivers large-scale capacity-building programmes across two primary tracks:

1. **GOT (Government Officer Training)** — specialized training cohorts for government officials across emerging technologies.
2. **Bootcamp Track** — intensive hands-on technical bootcamps for university students, educators, and professionals.

Previously, generating personalized certificates with verification QR codes, splitting multi-page bulk assessment scorecards into individual PDFs, pairing each participant's certificate + scorecard, and emailing them manually took **days of repetitive administrative effort** per batch.

I engineered a **full-stack Django automation platform** combining **Excel batch ingestion**, **pixel-accurate OpenCV/Pillow multi-font typesetting**, **dynamic QR embedding**, **automated 2-page-pair PDF scorecard splitting**, **missing-file reconciliation**, and **Mailjet v3.1 bulk HTML email dispatch**—reducing batch issuance time from **days to minutes**.

---

## 📊 Engineering Scale & System Snapshot

| Metric | Verified Scope | Engineering Notes |
| :--- | :--- | :--- |
| **Dual-Track Engines** | **2 Dedicated Django Apps** (`GOT/` + `BOOTCAMP/`) | Isolated models, admin batch actions, font layouts & email templates per track |
| **Application Codebase** | **2,607 LOC Python** + `16` Django Templates + CSS/JS | Clean `models.py`, `admin.py`, `GenerateCard.py`, `views.py`, `forms.py`, `urls.py` |
| **Custom Typography Assets** | **4 Custom `.ttf` Typefaces** | *Palatino Linotype Italic*, *Times New Roman*, *Verdana / Bold*, *Martian Mono* |
| **Batch Ingestion Schema** | **12-Column Excel Importer** (`openpyxl` + `pandas`) | Strict type validation (`roll_no`), whitespace normalization & detailed logging |
| **PDF & Image Processing** | **OpenCV + Pillow + `qrcode` + `PyPDF2`** | Automated PNG rendering, QR overlay, RGB→PDF conversion & 2-page pair splitting |
| **Bulk Email Dispatch** | **Mailjet REST API v3.1** | Base64 dual-PDF attachments, inline PNG brand logo (`ContentID`), regex email guard |

---

## ⚙️ End-to-End Automation Pipeline

```mermaid
flowchart LR
    A["1. Excel Batch Upload\n(openpyxl / pandas)"] --> B["2. Django Models & Admin\n(GotCertificates / BootcampCertificates)"]
    B --> C["3. QR Generation\n(Participant + Cert No + Dates)"]
    C --> D["4. OpenCV + Pillow Render\n(Custom TTF + QR Overlay → PDF)"]
    E["5. Bulk Scorecard PDF\n+ Excel Roll/Name Map"] --> F["6. PyPDF2 Pair Splitter\n(2 Pages per Participant)"]
    D --> G["7. Reconciliation Engine\n(Pair Cert + Scorecard\n+ Missing Files Report)"]
    F --> G
    G --> H["8. Mailjet v3.1 Dispatch\n(Dual PDFs + Inline Logo\n+ LinkedIn Guide)"]
```

### Workflow Stages

1. **Template Management (`CertificateTemplate`):** Administrators upload high-resolution certificate background templates directly via Django Admin; the generator automatically selects the latest uploaded template.
2. **Excel Batch Ingestion (`/import-certificates/`):** Parses cohort spreadsheets (`roll_no`, `full_name`, `father_name`, `course_name`, `training_name`, `email`, `start_date`, `end_date`, `issue_date`, `qr_url`, `cert_no`, `certificate`), validates numeric roll numbers and column counts, and populates the database.
3. **One-Click Django Admin Batch Certificate Generation:** Selecting any subset of records triggers QR code generation (encoding participant name, track/course, dates, and certificate number), OpenCV/Pillow text rendering across multiple custom fonts, QR image compositing, and RGB-normalized PDF export.
4. **Automated 2-Page-Pair Scorecard Splitting (`/splitpdfs/`):** Accepts a combined multi-participant scorecard PDF alongside the cohort Excel sheet, verifies page-pair alignment (`total_pages // 2`), and splits it into `<roll_no>_<full_name>_scorecard.pdf` files via `PyPDF2`.
5. **Reconciliation & Cleanup (`/move-files/`):** Matches each `<name>_<roll_no>_certificate.pdf` with `<roll_no>_<name>_scorecard.pdf` into normalized per-participant directories, logs any mismatches to `missing_files_report.txt` (returning structured JSON counts), and cleans up intermediate `.png` renders.
6. **Transactional Bulk Email Dispatch (`/upload/`):** Validates recipient emails via regex, base64-encodes both PDF attachments plus an inline brand logo (`logo.png` via `ContentID`), renders a personalized HTML email with step-by-step **LinkedIn Certification sharing instructions**, dispatches via Mailjet v3.1 with `tqdm` progress telemetry, and returns a final summary (`Total / Sent / Failed`).

➡️ Read the full stage-by-stage walkthrough in [docs/platform-features.md](docs/platform-features.md).

---

## 🔀 Dual-Track Architecture (`GOT` vs. `BOOTCAMP`)

| Dimension | `GOT` (Government Officer Training) | `BOOTCAMP` (Student & Faculty Bootcamps) |
| :--- | :--- | :--- |
| **Target Audience** | Government officials (`training_name` + `course_name`) | University students, teachers & professionals |
| **Core Model** | `GotCertificates` (includes `training_name`) | `BootcampCertificates` |
| **Typesetting Engine** | `Palatino Linotype Italic` + `Times New Roman` + `Verdana / Bold` | `Times New Roman` + `Martian Mono SemiCondensed` |
| **QR Verification Text** | Encodes GOT training type, course, dates & certificate ID | Encodes Bootcamp course, dates & certificate ID |
| **Admin Actions** | Batch Generate PDFs + Export Selected to Excel (`.xlsx`) | Batch Generate PDFs + Export Selected to Excel (`.xlsx`) |
| **Shared Ops Pipeline** | Excel Import · 2-Page Scorecard Splitter · Reconciliation · Mailjet v3.1 | Excel Import · 2-Page Scorecard Splitter · Reconciliation · Mailjet v3.1 |

---

## 🧠 Engineering Highlights

- **Pixel-Accurate Dynamic Centering & Multi-Font Rendering:** `GenerateCard.py` uses `Pillow` (`ImageDraw.textbbox`) inside an `OpenCV` BGR↔RGB pipeline to dynamically measure string widths and center participant names, certificate numbers, training titles, and dates across 4 custom `.ttf` typefaces without text clipping.
- **Deterministic File Reconciliation (`missing_files_report.txt`):** Normalizes filename ordering differences (`<name>_<roll_no>_certificate.pdf` vs. `<roll_no>_<name>_scorecard.pdf`), pairs assets into isolated participant folders, flags any missing certificate or scorecard before email dispatch, and purges temporary PNG artifacts automatically.
- **Fault-Isolated Bulk Email Dispatch:** Pre-validates required Excel columns (`9` mandatory fields), email regex format, and attachment presence per row so one malformed record logs a structured warning (`logs/app.log`) and skips cleanly without halting the rest of the batch.
- **Zero-Friction LinkedIn Credential Onboarding:** Automatically embeds the participant's exact `Course Name`, `Issuing Organization`, and `Credential ID` inside each email alongside step-by-step instructions to publish their credential on LinkedIn.

➡️ Dive deeper into the design trade-offs in [docs/architecture-case-study.md](docs/architecture-case-study.md).

---

## 🛠️ Confirmed Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Web Framework** | Python 3, **Django**, `django-crispy-forms`, Django Admin (custom changelist & bulk actions) |
| **Image & Typesetting** | **OpenCV (`cv2`)**, **Pillow (`PIL`)**, **NumPy**, custom `.ttf` fonts |
| **QR & PDF Tooling** | **`qrcode`**, **`PyPDF2`** (`PdfReader` / `PdfWriter`), Pillow RGB→PDF conversion |
| **Data & Spreadsheets** | **`pandas`**, **`openpyxl`** (Excel import & `.xlsx` admin export) |
| **Email & Telemetry** | **`mailjet-rest` (API v3.1)**, Python `logging` (`logs/app.log`), **`tqdm`** |
| **Frontend & Storage** | HTML5, Bootstrap 5, Vanilla JS, SQLite (`db.sqlite3`) |

➡️ Full breakdown in [docs/technology-stack.md](docs/technology-stack.md).

---

## 🔒 Confidentiality & Privacy Scope

This showcase repository contains **architectural and engineering documentation only**. Mailjet API credentials (`mailjetconfig.json`), Django `SECRET_KEY`, participant Excel sheets, generated PDFs, SQLite databases, and institutional templates are strictly excluded.

---

## 👨‍💻 Author

**Lovnish Verma** — System Engineer @ IIT Ropar | AI/ML & Full-Stack Engineer (Ex-NIELIT Ropar)  
🌐 Portfolio: [lovnishverma.in](https://www.lovnishverma.in) · 💻 GitHub: [@lovnishverma](https://github.com/lovnishverma) · 💼 LinkedIn: [lovnishverma](https://www.linkedin.com/in/lovnishverma)
