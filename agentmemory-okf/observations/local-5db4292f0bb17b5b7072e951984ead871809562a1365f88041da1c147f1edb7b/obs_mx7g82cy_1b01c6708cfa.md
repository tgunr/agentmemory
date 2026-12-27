---
type: file_write
title: Write Apple Mail .emlx email extraction script
description: Python script to read and print email metadata for specific message rowids
resource: agentmemory://observation/obs_mx7g82cy_1b01c6708cfa
tags: ["Python email parsing", "Apple Mail .emlx format", "email header decoding", "HTML stripping", "file_write"]
timestamp: 2026-12-03T11:05:40.594936+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 4
confidence: 1
---
# Summary

A Python verification script was written to extract and print email metadata and bodies from Apple Mail .emlx files for five specific message rowids. The script handles header decoding, multipart content, HTML stripping, and signature trimming, and was written successfully with 2176 bytes.

## Facts
- Script written to /tmp/hermes-verify-triage-read3.py (resolved: /private/tmp/hermes-verify-triage-read3.py)
- 2176 bytes written, verification status ok
- Script indexes .emlx files under /Users/davec/Library/Mail/V10, excluding .partial.emlx files
- Target rowids: 246255, 246103, 248514, 240462, 221142
- Extracts From, To, Date, Subject, and body (text/plain preferred, HTML stripped as fallback)
- Strips reply signature block "##- Please type your reply above this line -##" from bodies

## Concepts
- Python email parsing
- Apple Mail .emlx format
- email header decoding
- HTML stripping

## Files
- `/tmp/hermes-verify-triage-read3.py`

_Importance: 4 · Confidence: 1_
