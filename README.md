# 🖼️ Convertify

A modern web file converter with a polished, animated interface.

**URL:** [convertify.uz](https://convertify.uz)  
**Version:** 1.0.1

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-3.0-green.svg)](https://flask.palletsprojects.com)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 🔐 Privacy and security

- 📁 **No file storage.** Files are deleted right after conversion.
- 🔒 **No tracking.** No personal data is collected.
- 🌐 **Vercel Serverless.** Processing happens in an ephemeral environment.
- 💻 **Open source.** You can check the code yourself.

> **How it works:** you upload a file → it is stored temporarily in an isolated serverless environment → converted → sent back to you → **deleted immediately**. There is no persistent storage.

[Privacy policy](https://convertify.uz/privacy)

---

## ✨ Features

- 🎨 **Modern UI** with gradients, animations and a glass effect
- 🌓 **Dark and light themes**, with the choice remembered
- 🎭 **Smooth animations**, including a custom select with cascading options
- 📱 **Responsive** on any device
- ☁️ **Drag & drop** file upload
- ⚡ **Fast conversion**, processed on the server in seconds
- 🔍 **SEO-optimized**: meta tags, Schema.org markup, sitemap
- 🌐 **Multilingual**: Russian, English and Uzbek

---

## 🚀 What's implemented

### Interface

| Component       | Description                                              |
| --------------- | -------------------------------------------------------- |
| 🌓 Theme        | Light/dark toggle saved in localStorage                  |
| 📤 Upload       | Drag & drop zone, or click to pick a file                |
| 👁️ Preview      | Shows the selected file's name and size                  |
| 🎯 Select       | Animated, custom-styled output format picker             |
| 🔄 Progress     | Loading animation during conversion                      |
| 📱 Responsive   | Mobile and desktop layouts                               |
| 🌐 Languages    | RU / EN / UZ with instant switching                      |

### Conversion

| Input format       | Output formats                  | Description                               |
| ------------------ | ------------------------------- | ----------------------------------------- |
| **PNG, JPG, JPEG** | PDF, PNG, JPEG, WebP, ICO, TIFF | Image conversion                          |
| **PDF**            | PNG, JPEG, DOCX                 | PDF to images or Word                     |
| **DOCX**           | PDF, PNG, JPEG                  | Word to PDF or images (Cyrillic supported) |

### Technical details

- ✅ Validation of uploaded file types (PNG, JPG, JPEG, PDF, DOCX)
- ✅ File size limit (16 MB max)
- ✅ Unique names for temporary files
- ✅ Automatic cleanup of temporary files after conversion
- ✅ Correct MIME types for downloads
- ✅ Correct encoding of Cyrillic file names (RFC 5987)
- ✅ Clear inline error messages

---

## 🛠️ Tech stack

### Frontend

```
├── HTML5 + CSS3 (CSS variables, animations, gradients)
├── Vanilla JavaScript (ES6+)
├── Google Fonts (Inter)
└── SVG icons
```

### Backend

```
├── Python 3.8+
├── Flask 3.0
├── Pillow >=10.0.0 (image processing)
├── PyMuPDF >=1.23.0 (PDF to images)
├── python-docx >=1.0.0 (DOCX to PDF)
├── reportlab >=4.0.0 (PDF generation)
├── pdf2docx >=0.5.8 (PDF to DOCX)
└── Vercel Serverless (deployment)
```

---

## 📁 Project structure

```
Convertify/
├── app.py                      # Flask app (routes only)
├── requirements.txt            # Dependencies
├── vercel.json                 # Vercel config
├── README.md                   # Documentation
├── templates/
│   ├── index.html              # Main page
│   └── privacy.html            # Privacy policy
├── static/
│   ├── css/
│   │   ├── style.css           # Main styles
│   │   └── privacy.css         # Privacy page styles
│   ├── js/
│   │   └── app.js              # Client-side logic
│   ├── fonts/                  # Favicon
│   └── *.png/.ico              # Icons
├── services/                   # Business logic (modular)
│   ├── __init__.py             # Exports
│   ├── config.py               # Constants and settings
│   ├── converter.py            # Single conversion interface
│   ├── image_converter.py      # Image conversion
│   ├── pdf_converter.py        # PDF conversion
│   ├── docx_converter.py       # DOCX conversion
│   ├── validators.py           # File validation
│   ├── formats.py              # Format registry (+lru_cache)
│   ├── font_manager.py         # Font caching
│   ├── file_handler.py         # File handling
│   └── response_builder.py     # HTTP responses
├── fonts/
│   └── Roboto-Regular.ttf      # Font with Cyrillic support
└── uploads/                    # Temporary files (cleaned up)
```

---

## 🏃 Running locally

### Requirements

- Python 3.8 or later
- pip

### Setup

```bash
# 1. Clone the repository
git clone https://github.com/Vuek0/Convertify.git
cd Convertify

# 2. Create a virtual environment
python -m venv venv

# 3. Activate it
# Windows:
venv\Scripts\activate
# Linux/macOS:
source venv/bin/activate

# 4. Install dependencies
pip install -r requirements.txt

# 5. Start the app
python app.py
```

### Usage

Open **http://localhost:5000** in your browser.

1. Drag a file in or click to pick one
2. Choose the output format
3. Click "Convert"
4. The file downloads automatically

---

## 📊 Architecture

```
┌─────────────────────────────────────────────────────────┐
│                     Frontend (HTML/JS)                  │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │ Drag&Drop   │  │ Format Select│  │ Theme Toggle  │  │
│  └─────────────┘  └──────────────┘  └───────────────┘  │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼ POST /convert
┌─────────────────────────────────────────────────────────┐
│                  Backend (Flask + Services)             │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │ validators  │→ │ file_handler │→ │  converter    │  │
│  └─────────────┘  └──────────────┘  └───────────────┘  │
│                          │                              │
│                          ▼                              │
│  ┌─────────────────────────────────────────────────┐   │
│  │  image_converter │ pdf_converter │ docx_converter│  │
│  └─────────────────────────────────────────────────┘   │
│                          │                              │
│                  ┌───────────────┐                     │
│                  │ font_manager  │ (font cache)        │
│                  └───────────────┘                     │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
              ┌───────────────────────┐
              │  Vercel Serverless    │
              │  (ephemeral storage)  │
              └───────────────────────┘
```

---

## 🤝 Contributing

1. Fork the repository
2. Create a branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add AmazingFeature'`)
4. Push the branch (`git push origin feature/AmazingFeature`)
5. Open a pull request

---

## 📬 Contact

- **GitHub Issues:** [Report a problem](https://github.com/Vuek0/Convertify/issues)
- **Privacy policy:** [convertify.uz/privacy](https://convertify.uz/privacy)

---

<div align="center">

**Convertify**: fast, secure, and careful with your files ❤️

[⬆️ Back to top](#-convertify)

</div>
