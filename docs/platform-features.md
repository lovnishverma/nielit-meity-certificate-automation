# Feature & Route Specification — NIELIT FutureSkills PRIME Certificate & Dispatch Engine

[← Back to Main README](../README.md)

---

## 1. HTTP Route & View Inventory (`nielitcertapp/urls.py`)

| Path | URL Name | View | Template / Response | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| `/` | `index` | `index_view` | `index.html` | Operator landing page & pipeline navigation |
| `/signup/` | `signup` | `signup_view` | `signup.html` | Account creation with `SignUpForm` (Bootstrap styled + notification opt-in) |
| `/login/` | `login` | `login_view` | `login.html` | Session authentication via `LoginForm` |
| `/logout/` | `logout` | `LogoutView` | Redirect → `index` | Ends authenticated operator session |
| `/import-certificates/` | `import_certificates` | `import_certificates` | `import_certificates.html` | Bulk 12-column Excel ingestion into `GotCertificates` / `BootcampCertificates` |
| `/splitpdfs/` | `upload_files` | `upload_files` | `splitpdfs.html` | Uploads bulk scorecard PDF + Excel roster; splits 2-page pairs via `PyPDF2` |
| `/move-files/` | `move_files` | `move_files` | `move_files.html` / `JsonResponse` | Reconciles certificates + scorecards, writes missing-file report, deletes PNGs |
| `/upload/` | `upload` | `email_sender` | `upload.html` / `JsonResponse` | Uploads dispatch Excel, sends Mailjet v3.1 emails, cleans temp Excel, returns summary |
| `/admin/` | Django Admin | `CertificatesAdmin` | `admin/certificates_changelist.html` | Template upload, batch QR/PDF certificate generation, `.xlsx` export |

---

## 2. Excel Input Contracts

### A. Database Import Schema (`/import-certificates/`, 12 Columns)
`roll_no` · `full_name` · `father_name` · `course_name` · `training_name` · `email` · `start_date` · `end_date` · `issue_date` · `qr_url` · `cert_no` · `certificate`
- Casts `roll_no` to `int(float(roll_no))`, skips completely blank rows, and trims string fields.

### B. Bulk Email Dispatch Schema (`/upload/`, 9 Mandatory Columns)
`full_name` · `father_name` · `email` · `course_name` · `start_date` · `end_date` · `issue_date` · `roll_no` · `cert_no`
- Pre-validates required column set before iterating rows; resolves `moved_files/<roll_no>_<full_name>/<roll_no>_<full_name>_certificate.pdf` and `_scorecard.pdf`.

---

## 3. Django Admin Batch Actions (`admin.py`)

- **`generate_certificates`:**
  1. Fetches the latest `CertificateTemplate` (`order_by('-uploaded_at').first()`).
  2. Generates a per-participant QR PNG containing full name, track/course, dates, and certificate number.
  3. Invokes `GenerateCard.write_text(...)` and `GenerateCard.write_qr(...)` to produce the composited certificate PNG.
  4. Converts the PNG to RGB PDF (`Image.open(...).convert('RGB').save(pdf_path)`), binds `obj.certificate`, and saves the model.
- **`export_user_certificates_to_excel`:**
  - Streams selected queryset fields into `user_certificates.xlsx` (`application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`) via `pandas.ExcelWriter(..., engine='openpyxl')`.
- **Custom Changelist & Template Tag:**
  - `admin/certificates_changelist.html` injects a direct `"Go to Homepage"` shortcut in Django Admin (`admin:go_to_homepage`).
  - `templatetags/forms_tags.py` provides the `|add_class` filter for clean Bootstrap form control styling.
