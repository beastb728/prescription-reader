# prescription-reader

Turn a photo of a doctor's prescription into structured data: medicine names, doses and instructions.

> **Status: early, phase 3 of 6.** The printed-prescription OCR path works end to end (image → cleaned text). Handwriting support, the medicine/instruction parser and the app are not built yet; their files are placeholders.

## Pipeline

```
photo ──> preprocess ──> detect type ──> OCR ──> normalise ──> parse ──> structured JSON
          (done)         (todo)          printed: done      (done)       (todo)
                                         handwritten: todo
```

| Stage | File | What it does |
| --- | --- | --- |
| Preprocess | `ocr/preprocess.py` | OpenCV: grayscale, Gaussian blur to remove noise, adaptive threshold for uneven lighting |
| Printed OCR | `ocr/printed.py` | Tesseract with `--psm 6` (treat the page as one block of text) |
| Normalise | `parser/normalize.py` | Strips OCR junk symbols, fixes units (`mg`, `ml`), collapses whitespace, drops garbage lines |
| Detect type | `ocr/detect_type.py` | *Planned:* tell printed from handwritten |
| Handwritten OCR | `ocr/handwritten.py` | *Planned* |
| Parse | `parser/medicine.py`, `parser/instructions.py`, `parser/structurer.py` | *Planned:* pull out medicine, strength, frequency and duration |
| App | `app.py` | *Planned* |

## Run it

Needs [Tesseract](https://github.com/tesseract-ocr/tesseract) installed (`sudo apt install tesseract-ocr`).

```bash
pip install -r requirements.txt
mkdir -p data/input data/output   # put a prescription photo in data/input/sample.jpg
python -m scripts.test_preprocess
python -m scripts.test_normalize   # prints raw OCR and the cleaned text
```
