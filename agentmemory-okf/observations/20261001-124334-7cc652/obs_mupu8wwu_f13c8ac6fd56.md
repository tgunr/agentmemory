---
type: CommandRun
title: Found IMAGE_EXTENSIONS and scan imports across codebase
description: grep for image extension references and requirements inspection
resource: agentmemory://observation/obs_mupu8wwu_f13c8ac6fd56
tags: ["IMAGE_EXTENSIONS", "scan function import", "Python project dependencies", "commandrun"]
timestamp: 2026-10-01T17:58:58.971475+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

Ran grep to locate all references to IMAGE_EXTENSIONS and scan imports across imgtagplus and tests, then displayed deduplicated requirements. The scanner module is the single source of truth for image extensions, consumed by server.py and app.py, with tests covering scanner functionality.

## Facts
- imgtagplus/scanner.py line 15 defines IMAGE_EXTENSIONS: set[str]
- imgtagplus/scanner.py lines 51 and 67 use IMAGE_EXTENSIONS for suffix validation
- imgtagplus/server.py line 31 imports IMAGE_EXTENSIONS and scan from imgtagplus.scanner
- imgtagplus/server.py line 298 checks suffix against IMAGE_EXTENSIONS
- imgtagplus/app.py line 21 imports scan from imgtagplus.scanner
- tests/test_scanner.py line 7 imports scan from imgtagplus.scanner
- requirements.txt includes Pillow>=10.0.0, fastapi>=0.109.0, huggingface-hub>=0.20.0, numpy>=1.24.0, onnxruntime>=1.16.0, psutil>=5.9.0, uvicorn>=0.27.0, and -r requirements-full.txt

## Concepts
- IMAGE_EXTENSIONS
- scan function import
- Python project dependencies

## Files
- `imgtagplus/scanner.py`
- `imgtagplus/server.py`
- `imgtagplus/app.py`
- `tests/test_scanner.py`
- `requirements.txt`

_Importance: 5 · Confidence: 1_
