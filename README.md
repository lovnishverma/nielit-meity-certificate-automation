<div align="center">

![NIELIT FutureSkills PRIME Automated Certificate & Email Dispatch Engine](assets/banner.svg)

# 🎓 NIELIT FutureSkills PRIME — Automated Certificate Generation, QR Verification & Bulk Email System

**End-to-End GovTech Automation Platform for MeitY & NASSCOM FutureSkills PRIME Programmes (NIELIT Chandigarh / Ropar)**

[![Initiative](https://img.shields.io/badge/Initiative-MeitY%20FutureSkills%20PRIME%20%E2%80%A2%20NASSCOM-F97316?style=for-the-badge)](docs/platform-features.md)
[![Role](https://img.shields.io/badge/Role-Project%20Engineer%20%26%20Lead%20Developer-0F766E?style=for-the-badge)](docs/my-contribution.md)
[![Stack](https://img.shields.io/badge/Stack-Django%20%E2%80%A2%20OpenCV%20%E2%80%A2%20Pillow%20%E2%80%A2%20PyPDF2%20%E2%80%A2%20Mailjet-1E293B?style=for-the-badge)](docs/technology-stack.md)
[![Tracks](https://img.shields.io/badge/Tracks-GOT%20(Govt.%20Officers)%20%26%20Bootcamp-0284C7?style=for-the-badge)](docs/architecture-case-study.md)
[![License: MIT (Docs)](https://img.shields.io/badge/Docs%20License-MIT-16A34A?style=for-the-badge)](LICENSE)

> **Public Engineering Portfolio Showcase (Documentation Only)**  
> This repository provides an in-depth **architectural and technical breakdown** of the automated document-imaging, QR compositing, PDF scorecard splitting, file reconciliation, and transactional bulk-email orchestration platform I engineered at **NIELIT** for **MeitY / NASSCOM FutureSkills PRIME** cohorts (**GOT** & **Bootcamp**).  
> **All institutional templates, Mailjet API credentials, SQLite databases, participant Excel records, and proprietary files are strictly excluded.**

[📖 Feature & API Spec](docs/platform-features.md) · [🧠 Technical Case Studies](docs/architecture-case-study.md) · [🛠️ Tech Stack](docs/technology-stack.md) · [👨‍💻 Engineering Ownership](docs/my-contribution.md)

</div>

---

## 📑 Table of Contents

- [Executive Overview](#-executive-overview)
- [Engineering Scale & System Snapshot](#-engineering-scale--system-snapshot)
- [System Architecture & End-to-End Sequence](#-system-architecture--end-to-end-sequence)
- [Relational Data Model](#-relational-data-model)
- [Computer Vision & Typography Pipeline](#-computer-vision--typography-pipeline)
- [PDF Scorecard Splitting & Reconciliation Engine](#-pdf-scorecard-splitting--reconciliation-engine)
- [Transactional Bulk Email Architecture](#-transactional-bulk-email-architecture)
- [Dual-Track Comparison (`GOT` vs. `BOOTCAMP`)](#-dual-track-comparison-got-vs-bootcamp)
- [HTTP Endpoints & Operator Workflow](#-http-endpoints--operator-workflow)
- [Production Hardening & Scalability Roadmap](#-production-hardening--scalability-roadmap)
- [Confidentiality & Privacy Scope](#-confidentiality--privacy-scope)

---

## 🎯 Executive Overview

Under the **Ministry of Electronics and Information Technology (MeitY)** and **NASSCOM FutureSkills PRIME** national capacity-building initiative, **NIELIT** trains large cohorts across emerging technologies (Big Data, AI/ML, IoT, AR/VR, Cloud) under two distinct programme tracks:

1. **`GOT` (Government Officer Training)** — specialized training batches for central and state government officers (`training_name` + `course_name` tracks).
2. **`BOOTCAMP` Track** — intensive technical bootcamps for university students, educators, and working professionals.

Before this platform, issuing cohort credentials required manually editing templates, generating verification QR codes one by one, splitting monolithic 2-page-per-candidate assessment scorecard PDFs, matching files by roll number, and attaching pairs to hundreds of individual emails—consuming **days of manual administrative work** per batch.

I architected a **dual-track Django automation platform** integrating **Excel batch ingestion**, **OpenCV + Pillow pixel-accurate multi-font rendering**, **dynamic QR embedding**, **`PyPDF2` 2-page-pair scorecard splitting**, **deterministic directory reconciliation with missing-file telemetry**, and **Mailjet REST API v3.1 bulk HTML dispatch**—compressing end-to-end cohort issuance from **days to minutes**.

---

## 📊 Engineering Scale & System Snapshot

| Metric | Verified Scope | Technical Notes |
| :--- | :--- | :--- |
| **Dual-Track Engines** | **2 Isolated Django Projects** (`GOT/` + `BOOTCAMP/`) | Track-specific models, coordinate maps, font hierarchies & email payloads |
| **Application Codebase** | **2,607 LOC Python** + `16` Django Templates + CSS/JS | `models.py`, `admin.py`, `Card/GenerateCard.py`, `views.py`, `forms.py`, `urls.py` |
| **Typography Assets** | **4 Custom `.ttf` Typefaces** | *Palatino Linotype Italic*, *Times New Roman*, *Verdana / Bold*, *Martian Mono* |
| **Batch Ingestion Schema** | **12-Column Excel Importer** (`openpyxl` + `pandas`) | Enforces integer `roll_no`, whitespace normalization & empty-row skipping |
| **Imaging & PDF Engine** | **OpenCV (`cv2`) + Pillow + `qrcode` + `PyPDF2`** | BGR↔RGB canvas pipeline, `textbbox` centering, `250×250` QR overlay, pair PDF split |
| **Email Dispatch Engine** | **Mailjet REST API v3.1** (`mailjet-rest`) | 9-column pre-flight check, regex validation, base64 PDFs, inline `ContentID` logo |

---

## ⚙️ System Architecture & End-to-End Sequence

```mermaid
flowchart TB
    subgraph Operator["Operator & Admin Layer (Bootstrap 5 + Django Admin)"]
        UP["Excel Roster Upload\n(/import-certificates/)"]
        ADM["Django Admin Changelist\n(Batch Select → Generate)"]
        SPL["Bulk Scorecard Splitter\n(/splitpdfs/)"]
        REC["Reconciliation & GC\n(/move-files/)"]
        DSP["Bulk Email Dispatcher\n(/upload/)"]
    end

    subgraph Core["Django Application Core (nielitcertapp)"]
        DB[("SQLite Registry\nCertificateTemplate · UserProfile\nGotCertificates · BootcampCertificates")]
        QR["QR Generator\n(qrcode · Version 1 · L-ECC)"]
        IMG["Render Engine (GenerateCard.py)\nOpenCV BGR↔RGB + Pillow textbbox\n+ Custom TTF + 250×250 QR Overlay"]
        PDF["PyPDF2 Engine\n(PdfReader / PdfWriter\n2*i, 2*i+1 Pair Slicing)"]
        FS["Media Pipeline\ncertificates/ · QR/ · splitedpdfs/ · moved_files/"]
    end

    subgraph External["External Delivery"]
        MJ["Mailjet REST API v3.1\n(Dual Base64 PDFs + Inline Logo)"]
        LOG["Telemetry & Diagnostics\napp.log · tqdm · missing_files_report.txt"]
    end

    UP --> DB
    ADM --> DB
    ADM --> QR --> IMG --> FS
    SPL --> PDF --> FS
    REC --> FS
    REC --> LOG
    DSP --> FS
    DSP --> MJ
    DSP --> LOG
```

### Operational Sequence

```mermaid
sequenceDiagram
    actor Admin
    participant Django as Django Admin / Views
    participant Card as GenerateCard (OpenCV + PIL)
    participant PDF as PyPDF2 Splitter
    participant FS as Media Storage
    participant Mailjet as Mailjet API v3.1

    Admin->>Django: 1. Upload latest template (CertificateTemplate)
    Admin->>Django: 2. Import 12-column roster (/import-certificates/)
    Admin->>Django: 3. Trigger "generate_certificates" on queryset
    loop Each Participant Record
        Django->>Card: Generate QR PNG (Name, Course, Dates, Cert No)
        Card->>Card: Render Name, Cert No, Dates, Course via textbbox
        Card->>Card: Composite 250x250 QR & convert RGB -> PDF
        Card->>FS: Save <Name>_<RollNo>_certificate.pdf
    end
    Admin->>Django: 4. Upload bulk scorecard PDF + Excel (/splitpdfs/)
    Django->>PDF: Slice pages [2*i, 2*i+1] per row
    PDF->>FS: Write <RollNo>_<Name>_scorecard.pdf
    Admin->>Django: 5. Run reconciliation (/move-files/)
    Django->>FS: Pair into moved_files/<RollNo>_<Name>/ & purge PNGs
    Admin->>Django: 6. Dispatch batch emails (/upload/)
    Django->>Mailjet: POST v3.1 (2 PDFs + inline logo + LinkedIn guide)
```

---

## 🗄️ Relational Data Model

```mermaid
erDiagram
    AUTH_USER ||--|| USER_PROFILE : "has one"
    CERTIFICATE_TEMPLATE {
        int id PK
        varchar name
        image template_image
        datetime uploaded_at
    }
    USER_PROFILE {
        int registration_id PK
        int user_id FK
        varchar full_name
        varchar university_college
        varchar course
        varchar branch
        boolean currently_pursuing
        varchar phone
        date date_of_birth
        varchar gender
        varchar work_profile
    }
    GOT_CERTIFICATES {
        int id PK
        int roll_no
        varchar full_name
        varchar father_name
        varchar course_name
        varchar training_name
        email email
        varchar start_date
        varchar end_date
        varchar issue_date
        url qr_url
        varchar cert_no
        file certificate
    }
    BOOTCAMP_CERTIFICATES {
        int id PK
        int roll_no
        varchar full_name
        varchar father_name
        varchar course_name
        email email
        varchar start_date
        varchar end_date
        varchar issue_date
        url qr_url
        varchar cert_no
        file certificate
    }
```

- **Template Resolution:** `CertificateTemplate.objects.order_by('-uploaded_at').first()` ensures operators can swap official programme artwork dynamically without touching code.
- **Work-Profile Enum:** `UserProfile.WORK_PROFILE_CHOICES` tracks `Student`, `Teacher`, `Working Professional`, `Unemployed`, and `Other` for MeitY demographic reporting.

---

## 🎨 Computer Vision & Typography Pipeline

`GenerateCard.py` bridges **OpenCV** (`cv2`) and **Pillow** (`PIL.Image`, `ImageDraw`, `ImageFont`) to render print-grade certificates at full template resolution:

1. **Color-Space Conversion:** Reads template images in OpenCV BGR, converts to `RGB` for anti-aliased TrueType rendering via `ImageDraw`, and converts back to `BGR` for OpenCV compositing.
2. **Dynamic Width Measurement (`textbbox`):**
   ```
   text_bbox  = draw.textbbox((0, 0), text, font=font)
   text_width = text_bbox[2] - text_bbox[0]
   x = (canvas_width - text_width) // 2      # when center=True
   ```
   This guarantees multi-word names and long course titles remain optically centered regardless of character count.
3. **Typography & Coordinate Hierarchy (`GOT` Engine):**
   - **Participant Name:** `Palatino Linotype Italic` (`131 px`, deep navy `RGB(0, 22, 60)`), centered at `y = 900` with calibrated horizontal offset.
   - **Training Title (`GOT`):** `Verdana Bold` (`50 px`) at `y = 1150` (`"Government Officer Training - {training_name}"`).
   - **Course Name:** `Verdana Bold` (`50 px`) at `y = 1310`.
   - **Programme Duration:** `Verdana Regular` (`42 px`) at `y = 1500` (`"{start_date} to {end_date} as part of FutureSkills PRIME Project."`).
   - **Certificate No & Issue Date:** `Times New Roman` (`40–45 px`) at `y = 2100`.
4. **QR Code Generation & Bounds-Checked Compositing:**
   - Generates a QR matrix (`qrcode.QRCode`, `ERROR_CORRECT_L`) embedding participant name, programme track, dates, and certificate ID.
   - Resizes the QR matrix to **`250×250` px** and overlays it onto `(130, 1750)` (GOT) or `(510, 1620)` (Bootcamp) after verifying canvas bounds (`x_start + w <= cert_width` and `y_start + h <= cert_height`).
5. **PDF Conversion:** Converts the composited PNG to RGB (`img.convert('RGB').save(pdf_path)`) and binds the resulting path back to the Django `FileField`.

---

## 📄 PDF Scorecard Splitting & Reconciliation Engine

1. **2-Page-Pair Slicing (`split_pdf_by_page_pairs`):**
   - Reads the combined bulk scorecard PDF via `PyPDF2.PdfReader` and maps each candidate row in the uploaded Excel sheet (`roll_no`, `full_name`) to `num_pairs = total_pages // 2`.
   - Enforces a pre-flight count guard (`if len(filenames) < num_pairs: raise ValueError(...)`) before slicing `[reader.pages[2 * i], reader.pages[2 * i + 1]]` into `<roll_no>_<full_name>_scorecard.pdf`.
2. **Filename Normalization & Pairing (`move_files`):**
   - Because certificate generation outputs `<name>_<roll_no>_certificate.pdf` while scorecard splitting outputs `<roll_no>_<name>_scorecard.pdf`, the reconciliation worker uses `rsplit("_", 1)` to extract `(name, roll_no)` safely even for multi-word names.
   - Verifies **both** PDFs exist before moving them into `moved_files/<roll_no>_<name>/`.
3. **Diagnostic Manifest & Storage Hygiene:**
   - Any missing certificate or scorecard is appended to `missing_files_report.txt` and returned via JSON (`missing_files_count`) so operators never ship incomplete packets.
   - Automatically deletes intermediate `.png` renders from `certificates/` and `QR/` once PDFs are reconciled.

---

## 📧 Transactional Bulk Email Architecture

The `/upload/` endpoint (`send_emails`) executes a multi-stage validation and delivery pipeline via **Mailjet REST API v3.1**:

1. **Schema Pre-Flight:** Asserts all `9` mandatory columns (`full_name`, `father_name`, `email`, `course_name`, `start_date`, `end_date`, `issue_date`, `roll_no`, `cert_no`) are present in the uploaded Excel workbook before processing row 1.
2. **Per-Row Sanitization:** Enforces non-empty identity fields, regex email validation (`^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$`), and file existence verification for both `<roll_no>_<name>_certificate.pdf` and `<roll_no>_<name>_scorecard.pdf`.
3. **MIME & Base64 Payload Assembly:** Attaches both PDFs (`ContentType: "application/pdf"`) alongside an inline `logo.png` (`InlineAttachments` with `ContentID: "logo"`).
4. **LinkedIn Credential Call-to-Action:** Injects exact `Certification Name`, `Issuing Organization`, and `Credential ID` values into the HTML body with step-by-step instructions for participants to publish verified credentials on LinkedIn.
5. **Fault Isolation & Telemetry:** Wraps every recipient send in isolated error handling with `tqdm` batch progress bars, `logs/app.log` persistence, and a summary payload (`Total emails / Sent / Failed`).

---

## 🔀 Dual-Track Comparison (`GOT` vs. `BOOTCAMP`)

| Dimension | `GOT` (Government Officer Training) | `BOOTCAMP` (Student & Faculty Bootcamps) |
| :--- | :--- | :--- |
| **ORM Model** | `GotCertificates` (includes `training_name`) | `BootcampCertificates` |
| **Typography** | *Palatino Linotype Italic* + *Verdana / Bold* + *Times New Roman* | *Times New Roman* + *Martian Mono SemiCondensed* |
| **QR Placement** | `(130, 1750)` (`250×250` px) | `(510, 1620)` (`250×250` px) |
| **QR Payload** | Encodes GOT training type, course, dates & certificate no | Encodes Bootcamp course, dates & certificate no |
| **Admin Actions** | Batch `generate_certificates` + `export_user_certificates_to_excel` | Batch `generate_certificates` + `export_user_certificates_to_excel` |
| **Operator Views** | `/import-certificates/`, `/splitpdfs/`, `/move-files/`, `/upload/` | `/import-certificates/`, `/splitpdfs/`, `/move-files/`, `/upload/` |

---

## 🌐 HTTP Endpoints & Operator Workflow

| Route | View / Handler | Method(s) | Responsibility |
| :--- | :--- | :--- | :--- |
| `/` | `index_view` | `GET` | Operator dashboard & workflow launcher |
| `/signup/` | `signup_view` | `GET`, `POST` | Operator registration (`SignUpForm`) |
| `/login/` & `/logout/` | `login_view`, `LogoutView` | `GET`, `POST` | Session authentication (`LoginForm`) |
| `/import-certificates/` | `import_certificates` | `GET`, `POST` | 12-column Excel ingestion (`openpyxl`) |
| `/splitpdfs/` | `upload_files` | `GET`, `POST` | Bulk PDF upload + 2-page-pair splitting (`PyPDF2`) |
| `/move-files/` | `move_files` | `GET`, `POST` | Certificate/scorecard pairing, report & PNG cleanup |
| `/upload/` | `email_sender` | `GET`, `POST` | Excel-driven Mailjet v3.1 bulk dispatch + JSON summary |
| `/admin/` | `CertificatesAdmin` | `GET`, `POST` | Template management, batch QR/PDF gen, `.xlsx` export |

➡️ Full endpoint & form specifications in [docs/platform-features.md](docs/platform-features.md).

---

## 🛡️ Production Hardening & Scalability Roadmap

While engineered for rapid on-premise/local institutional batch runs, scaling this platform to multi-centre cloud SaaS deployment motivates the following documented architectural upgrades:

- **Secrets & CSRF Hardening:** Move `mailjetconfig.json` credentials and Django `SECRET_KEY` strictly into environment variables, and enforce CSRF tokens + `@login_required` across `/splitpdfs/`, `/move-files/`, and `/upload/`.
- **Asynchronous Task Queue (Celery + Redis):** Offload PDF generation (`PIL`/`OpenCV`) and Mailjet HTTP calls from synchronous Django request threads into chunked background workers for batches exceeding `1,000+` participants.
- **Unified Track Polymorphism:** Consolidate `GOT` and `BOOTCAMP` into a single parameterized Django project keyed by a `ProgramTrack` model (`font_config`, `coordinate_map`, `qr_template`).
- **Verification Endpoint & Object Storage:** Pair QR payloads with a public `/verify/<cert_no>/` lookup endpoint and store generated PDFs in S3-compatible object storage with presigned URLs.

---

## 🔒 Confidentiality & Privacy Scope

This showcase repository contains **technical documentation only**. Mailjet API keys (`mailjetconfig.json`), Django `SECRET_KEY`, participant `.xlsx` rosters, SQLite databases, and institutional certificate templates are strictly excluded.

---

## 👨‍💻 Author

**Lovnish Verma** — System Engineer @ IIT Ropar | AI/ML & Full-Stack Engineer (Ex-NIELIT Ropar)  
🌐 Portfolio: [lovnishverma.in](https://www.lovnishverma.in) · 💻 GitHub: [@lovnishverma](https://github.com/lovnishverma) · 💼 LinkedIn: [lovnishverma](https://www.linkedin.com/in/lovnishverma)
