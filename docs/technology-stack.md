# Confirmed Technology Stack — NIELIT FutureSkills PRIME Certificate & Dispatch Engine

[← Back to Main README](../README.md)

---

| Layer | Technology / Package | Technical Role |
| :--- | :--- | :--- |
| **Backend Framework** | **Python 3 + Django** (`>=3.2,<5.0`) | MVC routing, auth (`UserCreationForm` / `AuthenticationForm`), FileSystemStorage, custom Django Admin actions |
| **Form & UI Layer** | `django-crispy-forms`, `forms_tags.py`, **Bootstrap 5**, Bootstrap Icons | Responsive operator forms and custom changelist actions |
| **Computer Vision & Imaging** | **OpenCV (`opencv-python`, `opencv-contrib-python`)**, **NumPy**, **Pillow (`PIL`)** | High-res template loading, `BGR↔RGB` conversion, `textbbox` measurement, custom `.ttf` rendering, `250×250` QR compositing, RGB→PDF conversion |
| **Typography** | *Palatino Linotype Italic*, *Times New Roman*, *Verdana / Bold*, *Martian Mono* | Multi-weight certificate typography rendered at `32–131 px` |
| **QR Generation** | **`qrcode[pil]`** | Dynamic credential QR encoding (`ERROR_CORRECT_L`) |
| **PDF Processing** | **`PyPDF2`** (`PdfReader`, `PdfWriter`) | Lossless 2-page-pair scorecard slicing (`[2*i, 2*i+1]`) |
| **Spreadsheet Engine** | **`pandas`**, **`openpyxl`** | 12-column roster import, 9-column dispatch validation, `.xlsx` admin export |
| **Email Infrastructure** | **`mailjet-rest` (API v3.1)** | Base64 dual-PDF MIME attachments, inline `ContentID` logo, LinkedIn credential guide |
| **Observability** | Python `logging` (`logs/app.log`), **`tqdm`** | Persistent audit/error logging and CLI/server batch progress bars |
| **Persistence** | SQLite (`db.sqlite3`), Django `MEDIA_ROOT` | Relational registry for templates, profiles, and certificate paths |
