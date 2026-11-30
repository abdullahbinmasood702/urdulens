**350 lines, dataset: all**

| Engine | Lines | CER | WER | Exact lines | Speed |
|---|---|---|---|---|---|
| easyocr | 350 | 13.6% | 49.0% | 9.4% | 308 ms |
| tesseract | 350 | 45.6% | 60.7% | 30.3% | 40 ms |

**CER by style**

| Engine | nastaliq | naskh |
|---|---|---|
| easyocr | 20.9% | 8.7% |
| tesseract | 56.7% | 38.2% |

**CER by degradation**

| Engine | clean | mild | heavy |
|---|---|---|---|
| easyocr | 10.6% | 14.7% | 14.8% |
| tesseract | 24.1% | 37.0% | 80.0% |
