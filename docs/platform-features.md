# Platform Features — NIELIT FutureSkills PRIME Certificate & Dispatch Engine

[← Back to Main README](../README.md)

---

## 1. Web Portal & Role Authentication
- Django-authenticated operator portal (`/signup/`, `/login/`, `/logout/`, `/`) built with Bootstrap 5 templates (`index.html`, `upload.html`, `splitpdfs.html`, `move_files.html`, `import_certificates.html`).
- `UserProfile` model tracking participant/trainee academic and work-profile metadata (`Student`, `Teacher`, `Working Professional`, `Unemployed`, `Other`).

## 2. Dynamic Certificate Template Registry
- `CertificateTemplate` model in Django Admin allows administrators to upload updated certificate artwork without touching Python code.
- Batch generation automatically selects the latest uploaded template (`order_by('-uploaded_at').first()`).

## 3. Bulk Excel Import & Export
- **`/import-certificates/`:** Ingests 12-column Excel rosters (`roll_no`, `full_name`, `father_name`, `course_name`, `training_name`, `email`, `start_date`, `end_date`, `issue_date`, `qr_url`, `cert_no`, `certificate`), skips blank rows, enforces numeric `roll_no`, and bulk-creates records.
- **Admin Excel Export Action:** `export_user_certificates_to_excel` exports selected records into a clean `.xlsx` workbook using `pandas` + `openpyxl`.

## 4. QR-Embedded Certificate PDF Generation
- **Django Admin Batch Action (`generate_certificates`):**
  - Encodes participant name, track/course, training dates, and certificate number into a QR image (`qrcode`).
  - Typesets personalized fields onto the template image (`OpenCV` + `Pillow` + custom `.ttf` fonts).
  - Composites the resized `250×250` QR code onto the certificate and exports an RGB-converted PDF saved back to the model's `FileField`.

## 5. Automated 2-Page Scorecard Splitter (`/splitpdfs/`)
- Accepts a combined bulk scorecard PDF + cohort Excel sheet.
- Validates page count against candidate count and outputs `<roll_no>_<full_name>_scorecard.pdf` files via `PyPDF2`.

## 6. Asset Reconciliation & Cleanup (`/move-files/`)
- Pairs each certificate PDF and scorecard PDF into `moved_files/<roll_no>_<name>/`.
- Logs missing certificates or scorecards into `missing_files_report.txt` and returns JSON diagnostics.
- Deletes temporary `.png` files from `certificates/` and `QR/` directories to keep storage clean.

## 7. Automated Mailjet Bulk Email Dispatch (`/upload/`)
- Validates Excel structure and email addresses.
- Sends personalized HTML emails via **Mailjet v3.1** with:
  - `<roll_no>_<name>_certificate.pdf` attachment
  - `<roll_no>_<name>_scorecard.pdf` attachment
  - Inline `logo.png` (`ContentID: "logo"`)
  - Step-by-step LinkedIn certification publishing instructions.
