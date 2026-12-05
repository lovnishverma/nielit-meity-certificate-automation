# Confirmed Technology Stack — NIELIT FutureSkills PRIME Certificate & Dispatch Engine

[← Back to Main README](../README.md)

---

| Layer | Technology / Library | Purpose in Platform |
| :--- | :--- | :--- |
| **Web Framework** | **Python 3 + Django** | Core MVC portal, authentication, URL routing, and Django Admin batch actions |
| **Admin & Forms** | `django-crispy-forms`, Custom Admin Changelist | Rapid Excel upload flows, list filtering, search, and batch generation triggers |
| **Image Processing** | **OpenCV (`cv2`)**, **Pillow (`PIL`)**, **NumPy** | Template loading, `textbbox` centering, custom `.ttf` rendering, QR compositing, PDF export |
| **QR Generation** | **`qrcode[pil]`** | Dynamic QR matrix generation embedding participant & credential metadata |
| **PDF Manipulation** | **`PyPDF2`** (`PdfReader`, `PdfWriter`) | Automated 2-page-pair scorecard splitting from bulk PDF exports |
| **Spreadsheet Engine** | **`pandas`**, **`openpyxl`** | Batch roster ingestion, column validation, and `.xlsx` export actions |
| **Transactional Email** | **`mailjet-rest` (API v3.1)** | High-deliverability HTML emails with base64 PDF attachments & inline PNG branding |
| **Frontend & UI** | HTML5, CSS3, **Bootstrap 5**, Bootstrap Icons | Responsive operator dashboards for upload, split, reconcile, and dispatch stages |
| **Observability** | Python `logging` (`app.log`), **`tqdm`** | Real-time batch progress bars and persistent audit/error logs |
| **Database** | SQLite (`db.sqlite3`) | Local relational persistence for user profiles, templates, and certificate registries |
