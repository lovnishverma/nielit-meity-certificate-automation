# Engineering Ownership & Contributions — NIELIT FutureSkills PRIME Certificate & Dispatch Engine

[← Back to Main README](../README.md)

---

## Role: Project Engineer & Lead Automation Developer (NIELIT)

Under the **MeitY & NASSCOM FutureSkills PRIME** national skilling initiative at **NIELIT**, I designed and implemented this full-stack Django automation platform to eliminate manual certificate preparation, scorecard splitting, and email dispatch bottlenecks across **Government Officer Training (`GOT`)** and **Bootcamp** batches.

### Key Technical Deliverables

1. **Pixel-Accurate Certificate & QR Rendering Engine (`GenerateCard.py`)**
   - Built the hybrid OpenCV + Pillow typesetting pipeline with dynamic `textbbox` centering, multi-font `.ttf` hierarchies, `250×250` QR code compositing, and automated RGB→PDF conversion invoked directly from Django Admin batch actions.

2. **2-Page-Pair PDF Scorecard Splitter & File Reconciliation (`views.py`)**
   - Implemented `PyPDF2` page-pair slicing aligned against cohort Excel rosters, paired with reverse-split filename normalization (`rsplit("_", 1)`), automated `missing_files_report.txt` diagnostics, and intermediate `.png` garbage collection.

3. **Transactional Mailjet v3.1 Bulk Email Dispatcher**
   - Engineered the Excel-driven Mailjet v3.1 pipeline with schema pre-flight assertions, regex email validation, base64 dual-PDF attachments, inline `ContentID` brand imagery, `tqdm` progress telemetry, and personalized LinkedIn certification onboarding instructions.

4. **Dual-Track Architecture (`GOT` & `BOOTCAMP`)**
   - Delivered isolated, track-tailored Django applications supporting government officials and university/bootcamp cohorts, reducing multi-day batch issuance workflows to minutes.
