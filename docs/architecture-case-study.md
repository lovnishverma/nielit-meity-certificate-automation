# Technical Architecture & Engineering Case Studies

[← Back to Main README](../README.md)

> Deep-dive engineering analysis of the **NIELIT FutureSkills PRIME Certificate Generation, Scorecard Splitting & Bulk Email Dispatch System** (`GOT` & `BOOTCAMP` tracks). All internal credentials, datasets, and proprietary templates are omitted.

---

## Case Study 1: Hybrid OpenCV + Pillow Pixel-Accurate Typography & QR Compositing

### Problem
Official government officer (`GOT`) and `BOOTCAMP` certificates require bespoke serif/italic typography (*Palatino Linotype Italic*, *Times New Roman*, *Verdana*) and variable-length text strings (multi-word participant names, multi-word course titles). OpenCV's built-in `cv2.putText()` only supports basic Hershey stroke fonts, while naive fixed `(x, y)` coordinates clip or misalign long strings.

### Solution Architecture
- **BGR ↔ RGB Canvas Bridging (`add_text_to_image`):**
  1. Loads high-resolution certificate artwork into NumPy via `cv2.imread(TEMPLATE_PATH)`.
  2. Converts color channels (`cv2.cvtColor(image, cv2.COLOR_BGR2RGB)`) into a `PIL.Image` drawing context.
  3. Computes exact glyph bounding boxes via `draw.textbbox((0, 0), text, font=font)` (`text_width = bbox[2] - bbox[0]`).
  4. Dynamically centers strings along the horizontal axis (`x = (pil_image.width - text_width) // 2` when `center=True`), or applies calibrated offsets relative to canvas width for right/left-aligned metadata (`Certificate_no`, `Issued_date`).
  5. Converts back to OpenCV BGR (`cv2.cvtColor(np.array(pil_image), cv2.COLOR_RGB2BGR)`) for lossless PNG staging.
- **Bounds-Checked QR Overlay (`write_qr`):**
  - Generates a `qrcode.QRCode` matrix (`version=1`, `ERROR_CORRECT_L`), resizes to `250×250` pixels via `cv2.resize`, verifies `x_start + 250 <= cert_width` and `y_start + 250 <= cert_height`, and slices the QR array directly into the template matrix (`(130, 1750)` for `GOT`; `(510, 1620)` for `BOOTCAMP`).
- **RGB-Normalized PDF Export:** Opens the composited `.png` via Pillow and saves `img.convert('RGB').save(pdf_path)` to eliminate alpha-channel PDF export errors before storing the relative path in the model's `FileField`.

---

## Case Study 2: Deterministic 2-Page-Pair PDF Scorecard Splitting (`PyPDF2`)

### Problem
Evaluation scorecards for an entire cohort arrive exported as a single concatenated PDF (two pages per candidate), which must be split and mapped deterministically to individual roll numbers and candidate names before email dispatch.

### Solution Architecture
- **Pre-Flight Row-to-Pair Invariant (`split_pdf_by_page_pairs`):**
  - Reads the uploaded PDF via `PyPDF2.PdfReader` and computes `num_pairs = len(reader.pages) // 2`.
  - Reads the companion Excel roster via `pandas.read_excel`, validates presence of `'full_name'` and `'roll_no'`, and constructs canonical filenames: `<roll_no>_<full_name>_scorecard.pdf`.
  - Fails fast (`ValueError`) if `len(filenames) < num_pairs` so page shifts never misattribute a candidate's scorecard to the wrong person.
- **Zero-Recompression Slicing:** Iterates `i in range(num_pairs)`, appends `reader.pages[2 * i]` and `reader.pages[2 * i + 1]` into a fresh `PdfWriter`, and streams directly to `media/splitedpdfs/`.

---

## Case Study 3: Cross-Convention Filename Reconciliation & Artifact Cleanup

### Problem
The certificate renderer writes `<full_name>_<roll_no>_certificate.pdf` while the scorecard splitter writes `<roll_no>_<full_name>_scorecard.pdf`. Moreover, multi-word names contain spaces and underscores, and intermediate `.png` renders accumulate rapidly across multi-hundred-student cohorts.

### Solution Architecture
- **Safe Reverse Split (`rsplit("_", 1)`):** In `move_files`, strips `_certificate.pdf` and splits strictly on the **last** underscore (`name, roll_no = parts[0].strip(), parts[1].strip()`), reconstructing the canonical folder and prefix `<roll_no>_<name>`.
- **Atomic Pairing & Missing-File Audit:** Checks `os.path.exists(certificate_path) and os.path.exists(scorecard_path)` before moving both files into `media/moved_files/<roll_no>_<name>/`. Any incomplete pair is appended to `missing_files_report.txt` and surfaced in the JSON response (`missing_files_count`) prior to email dispatch.
- **Intermediate PNG Garbage Collection:** Iterates over `certificates/` and `QR/` folders after pairing to remove temporary `.png` artifacts, retaining only final `.pdf` deliverables.

---

## Case Study 4: Fault-Isolated Transactional Bulk Email Pipeline (Mailjet v3.1)

### Problem
Bulk cohort delivery over basic SMTP frequently hits connection throttling, fails on invalid email strings, or drops attachments silently.

### Solution Architecture
- **9-Column Schema Validation:** Before sending a single email, `send_emails` verifies `{full_name, father_name, email, course_name, start_date, end_date, issue_date, roll_no, cert_no}.issubset(data.columns)`.
- **Per-Recipient Guardrails:** Validates email syntax via compiled regex (`^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$`) and confirms both PDF attachments exist on disk before base64-encoding.
- **Rich MIME Dispatch + Inline Branding:** Uses `mailjet_rest.Client(..., version='v3.1')` with dual PDF `Attachments`, an `InlineAttachments` PNG brand logo (`ContentID: "logo"`), and pre-populated LinkedIn Certification metadata.
- **Telemetry & Fault Isolation:** Wraps each recipient send in `try/except`, tracks progress via `tqdm`, logs status codes to `logs/app.log`, and returns `"Total emails: X, Sent: Y, Failed: Z"`.

---

## Case Study 5: Production Hardening & Scalability Blueprint

Documented technical observations from the codebase for scaling beyond single-operator local batches:
1. **Authentication & CSRF Protection:** Decorate `/splitpdfs/`, `/move-files/`, `/upload/`, and `/import-certificates/` with `@login_required` and remove `@csrf_exempt` (or pass Django's `X-CSRFToken` header in fetch requests).
2. **Environment-Driven Secrets:** Migrate `mailjetconfig.json` API keys and `settings.py` `SECRET_KEY` to environment variables (`os.environ`).
3. **Async Worker Offloading:** Move `generate_certificates` and `send_emails` to Celery + Redis tasks with chunked status polling so HTTP requests never time out on large cohorts.
4. **Database & Storage Upgrade:** Swap SQLite (`db.sqlite3`) for PostgreSQL and local `media/` storage for S3-compatible object storage when deploying across multiple NIELIT regional centres.
