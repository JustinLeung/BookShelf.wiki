# Scanning & OCR

`ScannerView` provides three methods for book recognition, all in a single view.

## 1. Barcode Scanning

Uses `DataScannerViewController` (iOS 16+) wrapped via `DataScannerRepresentable`.

- Detects EAN-13 and EAN-10 barcodes in real time
- Extracts ISBN directly from barcode data
- Triggers immediate book lookup via `BookAPIService`

## 2. Cover Photo OCR

For books without visible barcodes — photograph the cover and extract text.

### Pipeline

```
Camera capture (AVFoundation)
  → VNRecognizeTextRequest (Vision framework)
    → OCR error correction
      → ISBN extraction (regex)
      → Title/author extraction (NLP heuristics)
        → BookAPIService.smartSearch()
          → Ranked results presented to user
```

### OCR Error Correction

Common misreads are corrected via character substitution:

| OCR Output | Corrected |
|------------|-----------|
| `0` (zero) | `O` |
| `l` (lowercase L) | `I` |
| `\|` (pipe) | `I` |
| `rn` | `m` |

### ISBN Extraction

Regex patterns match both formats:
- **ISBN-13**: `978` or `979` prefix + 10 digits (with optional hyphens)
- **ISBN-10**: 9 digits + check digit (0–9 or X)

### Title & Author Extraction

When no ISBN is found, heuristic NLP identifies text:
- **Title candidates**: Larger/prominent text lines
- **Author candidates**: Capitalized proper nouns detected via `findPotentialAuthorNames()`
- Filters out common short words (articles, prepositions)

### OCR Status States

| State | Meaning |
|-------|---------|
| `idle` | Ready to scan |
| `processing` | Running Vision OCR |
| `searching` | Querying book APIs |
| `found` | Results ready |
| `error` | Recognition failed |

## 3. Manual ISBN Entry

Fallback numeric text field for typing an ISBN directly. Triggers the same lookup flow as barcode scanning.
