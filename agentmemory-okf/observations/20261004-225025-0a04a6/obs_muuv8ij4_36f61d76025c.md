---
type: FileRead
title: Read Hermes Web UI requirements.txt
description: /Users/davec/hermes-webui/requirements.txt
resource: agentmemory://observation/obs_muuv8ij4_36f61d76025c
tags: ["Python dependencies", "requirements.txt", "WebAuthn", "Edge TTS", "fileread"]
timestamp: 2026-10-05T06:25:30.829043+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 3
confidence: 1
---
# Summary

Read the Hermes Web UI requirements.txt file to inventory Python dependencies. The file documents core deps (PyYAML, cryptography) and clearly marks optional deps for Edge TTS, system metrics, and Office file preview, each with install hints and 503 fallback behavior when missing.

## Facts
- Core dependencies: pyyaml>=6.0, cryptography>=42.0
- Optional: edge-tts for Edge TTS speech engine (server returns 503 if absent)
- Optional: psutil>=5.9 for macOS/non-procfs CPU/RAM system-health metrics
- Optional: python-docx>=1.1.2, openpyxl>=3.1.5, python-pptx>=1.0.2 for .docx/.xlsx/.pptx Office preview
- File has 18 lines, 1059 bytes, not truncated

## Concepts
- Python dependencies
- requirements.txt
- WebAuthn
- Edge TTS

## Files
- `/Users/davec/hermes-webui/requirements.txt`

_Importance: 3 · Confidence: 1_
