# Newspaper OCR Pipeline

This project provides a minimal, researcher-friendly notebook to extract text from newspaper PDFs or images using OCR.

## What it does
- Takes a single PDF or image
- Runs OCR (Tesseract)
- Saves page-level and combined text outputs

## Setup

### 1. Create virtual environment
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 2. Install Python dependencies
```bash
pip install -r requirements.txt
```

### 3. Install Tesseract (required)

Mac (Homebrew):
```bash
brew install tesseract
```

Ubuntu:
```bash
sudo apt install tesseract-ocr
```

## Run

Start Jupyter:
```bash
jupyter notebook
```

Open:
```
notebooks/01_basic_ocr_pipeline.ipynb
```

## Output

Results are saved to:
```
data/processed/<filename>/
```

Includes:
- `raw_text.txt`
- `pages/page_XXX.txt`
- `metadata.json`

----

## Run the Newspaper Server
`python3 -m http.server 8000`
