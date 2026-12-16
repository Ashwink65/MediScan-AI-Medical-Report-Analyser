# MediScan AI – Medical Report Simplifier & Analyser 🩺

A Python & Flask web application that lets patients upload medical lab reports (PDF or image), extracts clinical parameters using **Tesseract OCR** and **OpenCV**, compares values against standard reference ranges, flags abnormalities, and presents plain-language explanations (with optional Tamil translation and downloadable PDF summary).

## 🎯 Problem Statement
Medical lab reports (CBC, LFT, KFT, Thyroid, Lipid Profile) use clinical abbreviations and numeric ranges that are difficult for non-medical users to interpret. MediScan AI bridges that gap with an open-source, privacy-respecting OCR + rule-based NLP pipeline.

## 🛠️ Tech Stack
- **Backend:** Python 3.10+, Flask 2.x
- **OCR & Image Processing:** Tesseract OCR 5.x (`pytesseract`), OpenCV 4.x, `pdf2image`
- **NLP & Simplification:** NLTK / spaCy, rule-based parameter extraction & template engine
- **Translation & Export:** `googletrans` (Tamil translation), ReportLab / FPDF (PDF export)
- **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES6+)

## ⚙️ Processing Pipeline
1. **File Upload:** Accepts PDF, JPG, PNG, BMP, or TIFF (up to 20 MB).
2. **Image Pre-processing:** Grayscale conversion, histogram equalization, Gaussian/median denoising, Otsu's thresholding, and deskewing (with PDF rasterization via `pdf2image`).
3. **OCR Extraction:** Tesseract (`OEM 3`, `PSM 6`) extracts raw text.
4. **Text Cleaning & Parameter Extraction:** Regex + curated dictionary extracts parameter names, values, units, and categories.
5. **Abnormality Detection:** Compares against WHO/standard reference ranges (`Normal`, `Low`, `High`, or `Critical`).
6. **Simplification & Output:** Generates patient-friendly explanations, optional Tamil translation, and a downloadable PDF report.

## 📊 Evaluation Results (50 Lab Reports)
| Metric | Result |
|---|---|
| OCR text-extraction accuracy (clear prints) | **> 94%** |
| OCR text-extraction accuracy (low-quality scans) | **75 – 85%** |
| Parameter identification accuracy (CBC) | **> 90%** |
| Abnormality classification accuracy | **> 95%** |
| Average processing time | **3 – 8 seconds / report** |

## 📁 Project Structure
```text
mediscan-ai/
├── app.py               # Flask application entry point
├── ocr_module.py        # Tesseract OCR + OpenCV pre-processing
├── analyzer.py          # Parameter extraction & classification
├── simplifier.py        # Plain-language explanation engine
├── reference_ranges.py  # Standard clinical reference ranges
├── templates/
│   └── index.html
├── static/
│   ├── style.css
│   └── main.js
└── requirements.txt
```

## 👤 Author
**Ashwin Kumar M** — Department of ECE, SRM Institute of Science and Technology, Ramapuram (Guided by Dr. Brenda M)

> *Disclaimer: This tool is for informational purposes only and does not replace professional medical advice or diagnosis.*
