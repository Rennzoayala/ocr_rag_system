# OCR-RAG (`OCRia-nano-1` + LiteParse)

Local CPU OCR setup using LlamaIndex's **OCRia-nano-1** (`ocria-nano@1.0.1`) via **LiteParse**, ready for Spanish and multilingual documents.

## Repository Contents

- `models/ocria-nano/` — Complete `ocria-nano@1.0.1` model package (`48.7 MB`) required by LiteParse:
  - `det.onnx`, `det.meta.json` — text line detector
  - `router.onnx` — automatic script/orientation router
  - `rec_latin.onnx`, `rec_latin.u8.onnx`, `rec_latin.charset.json` — Latin recognizer (supports Spanish characters: `áéíóúüñÁÉÍÓÚÜÑ¿¡`)
  - `rec_cjk.*`, `rec_rtl.*`, `rec_world.*` — additional script recognizers required by LiteParse's manifest check
  - `tablenet.onnx` — LayoutNet for tables and document layout
  - `runtime/onnxruntime.dll` — ONNX Runtime `1.31.1` for Windows x64
  - `manifest.json`, `LICENSE`
- `requirements.txt` — Python dependencies (`liteparse==2.22.0`)

## Setup on Target PC (After `git pull`)

### 1. Create a virtual environment and install LiteParse

```powershell
python -m venv .venv
.\.venv\Scripts\pip install -r requirements.txt
```

### 2. Point LiteParse to the repo's `models` directory

Set `LITEPARSE_MODEL_DIR` so LiteParse uses `models/ocria-nano` directly without downloading anything from Hugging Face:

```powershell
$env:LITEPARSE_MODEL_DIR = "$PWD\models"
.\.venv\Scripts\lit.exe models list
```

Or set it inside Python before parsing:

```python
import os
from pathlib import Path
from liteparse import LiteParse

os.environ["LITEPARSE_MODEL_DIR"] = str(Path(__file__).resolve().parent / "models")

parser = LiteParse(ocr_backend="ocria-nano", output_format="markdown")
result = parser.parse("documento_es.pdf")
print(result.text)
```

> **Note for Linux / macOS:** `models/ocria-nano/runtime/onnxruntime.dll` is the Windows x64 ONNX Runtime binary. On Linux or macOS, either point `ORT_DYLIB_PATH` to a local ONNX Runtime shared library (`libonnxruntime.so` / `libonnxruntime.dylib`) or run `lit models pull ocria-nano` once.

## License

`LiteParse` is licensed under Apache-2.0. The `OCRia-nano-1` weights in `models/ocria-nano/` are governed by `models/ocria-nano/LICENSE` (`ocria-nano-1-license`: free for personal use, research, and organizations under USD 2M annual revenue and USD 2M total funding).
