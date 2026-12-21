---
type: CommandRun
title: Smoke test failed importing _classify_derived_tags
description: CPU imgtagplus smoke test with offline model settings failed before tagging
resource: agentmemory://observation/obs_muqitlai_1fc665cfae1e
tags: ["imgtagplus", "Python import error", "smoke test", "CLIP ViT-B/32", "offline Hugging Face and Transformers", "tag classification", "commandrun"]
timestamp: 2026-10-02T05:26:54.471197+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 2
confidence: 1
---
# Summary

A smoke test attempted to exercise imgtagplus Tagger and _tag_with on a PNG using a CLIP ViT-B/32 model on CPU in offline mode. It failed at import time because the script expected _classify_derived_tags in imgtagplus.app, but that name is not available there, so no tagging or classification results were produced. This points to an API or import mismatch in the test harness.

## Facts
- Command ran in /Users/davec/Desktop/DXF/imgtagplus-fork using .venv/bin/python.
- The script set HF_HUB_OFFLINE=1 and TRANSFORMERS_OFFLINE=1 to force offline model/cache access.
- It planned to test /tmp/imgtagplus-smoke/smoke_test.png with model clip-vit-base-patch32, device cpu, tags=None, and threshold=None.
- Import failed at line 7: cannot import name '_classify_derived_tags' from 'imgtagplus.app' (/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py).
- The process exited with code 1 and produced no raw tags or derived axis output.

## Concepts
- imgtagplus
- Python import error
- smoke test
- CLIP ViT-B/32
- offline Hugging Face and Transformers
- tag classification

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tagger.py`
- `/tmp/imgtagplus-smoke/smoke_test.png`

_Importance: 2 · Confidence: 1_
