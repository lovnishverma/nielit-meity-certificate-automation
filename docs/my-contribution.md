# Engineering Ownership & Contributions — NIELIT FutureSkills PRIME Certificate & Dispatch Engine

[← Back to Main README](../README.md)

---

## Role: Software & Automation Engineer (NIELIT)

Under the **MeitY & NASSCOM FutureSkills PRIME** initiative at **NIELIT**, I designed and built this automated certificate generation, scorecard splitting, and bulk dispatch platform to replace multi-day manual workflows across government officer and student cohorts.

### Key Contributions

1. **Automated Certificate & QR Rendering Engine (`GenerateCard.py` + Django Admin)**
   - Built the OpenCV/Pillow image pipeline supporting dynamic text width measurement, multi-font typography, `250×250` QR code compositing, and automated RGB→PDF conversion directly from Django Admin selections.

2. **Bulk Scorecard Splitter & Reconciliation System**
   - Implemented the `PyPDF2` 2-page-pair splitter paired with Excel roster mapping and automated directory reconciliation (`move_files`) with `missing_files_report.txt` verification and PNG cleanup.

3. **Mailjet v3.1 Bulk Dispatch Pipeline**
   - Engineered the Excel-driven Mailjet dispatcher with schema validation, regex email filtering, base64 dual-PDF attachment encoding, inline brand imagery, `tqdm` telemetry, and LinkedIn credential-sharing templates.

4. **Dual-Track Operations (`GOT` & `BOOTCAMP`)**
   - Tailored isolated workflows for **Government Officer Training (GOT)** and **Bootcamp** cohorts, cutting batch turnaround from days to minutes.
