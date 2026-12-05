# Architectural Case Studies — NIELIT FutureSkills PRIME Certificate & Dispatch Engine

[← Back to Main README](../README.md)

> Non-confidential engineering case studies from automating certificate generation, scorecard splitting, and bulk email dispatch for **MeitY / NASSCOM FutureSkills PRIME** batches at **NIELIT**.

---

## Case Study 1: Pixel-Accurate Multi-Font Typesetting Across Arbitrary Name Lengths

### Problem
Government officer and bootcamp participant names vary widely in character length. Static text offsets cause long names to overflow certificate borders, while plain OpenCV `cv2.putText()` lacks support for serif/italic `.ttf` typography required for official certificates.

### Solution Architecture
- **OpenCV ↔ Pillow Hybrid Pipeline:** Loaded high-resolution certificate templates via OpenCV, converted regions to `PIL.Image`, measured exact bounding boxes via `ImageDraw.textbbox((0, 0), text, font=font)`, and computed centered `x = (pil_image.width - text_width) // 2` coordinates dynamically before converting back for composite QR placement.
- **Multi-Typeface Hierarchy:** Combined *Palatino Linotype Italic* (131 pt) for participant names, *Times New Roman* for certificate IDs and issue dates, and *Verdana / Martian Mono* for course/training metadata.

---

## Case Study 2: Automated 2-Page-Pair Scorecard Splitting & Folder Reconciliation

### Problem
Exam assessment exports arrive as a single monolithic PDF containing two scorecard pages per candidate, whereas certificate generation produces `<name>_<roll_no>_certificate.pdf` files. Sending mismatched documents to government officials or students is unacceptable.

### Solution Architecture
- **Deterministic Page-Pair Splitter (`split_pdf_by_page_pairs`):** Reads the bulk PDF via `PyPDF2.PdfReader`, validates `len(filenames) >= total_pages // 2` against the cohort Excel sheet, and writes strict 2-page PDFs named `<roll_no>_<full_name>_scorecard.pdf`.
- **Two-Stage Reconciliation (`move_files`):** Parses `<name>_<roll_no>_certificate.pdf` using `rsplit("_", 1)` (handling multi-word names safely), verifies both the certificate PDF and matching scorecard PDF exist before moving them into `<roll_no>_<name>/`, and writes any discrepancies to `missing_files_report.txt` while purging intermediate `.png` renders.

---

## Case Study 3: Fault-Isolated Bulk Transactional Email Dispatch (Mailjet v3.1)

### Problem
Sending hundreds of personalized emails with dual PDF attachments via standard SMTP frequently hits rate limits, fails silently on malformed addresses, or aborts mid-batch when a single participant is missing a file.

### Solution Architecture
- **Pre-Flight Schema & Regex Validation:** Verified all 9 mandatory Excel columns (`full_name`, `father_name`, `email`, `course_name`, `start_date`, `end_date`, `issue_date`, `roll_no`, `cert_no`) upfront and applied per-row regex validation before touching the Mailjet API.
- **Per-Participant Isolation & Telemetry:** Wrapped every dispatch in independent exception handling backed by rotating file + console logs (`logs/app.log`) and `tqdm` progress bars, delivering a deterministic `Total / Sent / Failed` summary JSON response.
- **LinkedIn Credential Adoption:** Embedded pre-filled certification metadata (`Course Name`, `Issuing Organization`, `Credential ID`) in the HTML email body to drive organic LinkedIn credential sharing.

---

## Case Study 4: Dual-Track Separation (`GOT` vs. `BOOTCAMP`)

### Problem
Government Officer Training (`GOT`) certificates require distinct fields (`training_name` alongside `course_name`), custom typography, and specialized QR metadata compared to student `BOOTCAMP` batches.

### Solution Architecture
- Maintained independent Django project modules (`GOT/` and `BOOTCAMP/`) with track-specific models (`GotCertificates` vs. `BootcampCertificates`), dedicated `GenerateCard.py` coordinate/font configs, and identical operator workflows (`/import-certificates/`, `/splitpdfs/`, `/move-files/`, `/upload/`, `/admin/`).
