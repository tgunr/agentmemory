---
type: FileRead
title: Read ImgTagPlus README.md
description: /Users/davec/Desktop/DXF/imgtagplus/README.md
resource: agentmemory://observation/obs_muoo7se7_9ff0bf2f512c
tags: ["AI image tagging", "CLIP (ViT-B/32)", "ONNX Runtime", "Microsoft Florence-2 VLM", "XMP sidecar files", "DAM systems", "Python CLI", "model caching", "fileread"]
timestamp: 2026-09-30T22:22:22.589513+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 3
confidence: 1
---
# Summary

Read the README.md for the ImgTagPlus project to understand its purpose, features, and usage. The project is a bulk AI image tagger supporting CLIP and Florence-2 models that writes XMP sidecar metadata compatible with major DAM software. It includes both headless CLI tagging and a local Web UI server with real-time monitoring.

## Facts
- ImgTagPlus is a Bulk AI image tagger that automatically tags images using CLIP (ViT-B/32) via ONNX Runtime or Microsoft Florence-2
- Tags are saved as XMP sidecar files compatible with Lightroom, Bridge, Darktable, digiKam, XnView, and other DAM systems
- Features include interactive Web UI, image viewer lightbox, bulk directory processing, cross-platform support (Linux, macOS, Windows), CLI manager, and detailed logging
- Installation options: pip install -r requirements.txt (full Florence + CLIP), requirements-clip.txt (CLIP-only), or pip install .
- CLI commands: imgtagplus -i ./photos/ -r for headless tagging, imgtagplus --start-server / --stop-server for Web UI
- Model cache locations: ~/.cache/imgtagplus or repo-local .cache/imgtagplus fallback; .cache/ is gitignored
- Frontend development uses npm install and npm run build:css for imgtagplus/static/input.css
- File is 6539 bytes, 193 total lines; read was truncated at line 100

## Concepts
- AI image tagging
- CLIP (ViT-B/32)
- ONNX Runtime
- Microsoft Florence-2 VLM
- XMP sidecar files
- DAM systems
- Python CLI
- model caching

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/README.md`

_Importance: 3 · Confidence: 1_
