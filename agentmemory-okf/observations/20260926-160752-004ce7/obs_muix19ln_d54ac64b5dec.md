---
type: Error
title: dxf-colorize script corrupted with SSH warning text
description: Running dxf-colorize --mode palette on uploaded PNG
resource: agentmemory://observation/obs_muix19ln_d54ac64b5dec
tags: ["corrupted script", "SSH known hosts warning", "DXF colorization", "error"]
timestamp: 2026-09-26T21:42:37.785142+00:00
source: agentmemory
session_id: 20260926_160752_004ce7
importance: 5
confidence: 1
---
# Summary

The dxf-colorize executable at /Users/davec/usr/bin/dxf-colorize appears corrupted or misconfigured; its first line is an SSH known-hosts warning rather than valid shell code, causing a syntax error. The script needs to be regenerated or reinstalled before it can process the uploaded PNG.

## Facts
- Command: /Users/davec/usr/bin/dxf-colorize /Users/davec/.hermes/images/upload_20260926_161114_1.png --mode palette
- File /Users/davec/usr/bin/dxf-colorize starts with text "Warning: Permanently added '192.168.88.7' (ED25519) to the list of known hosts."
- Bash reports syntax error near unexpected token '(' at line 1
- Exit code reported as 0 despite error

## Concepts
- corrupted script
- SSH known hosts warning
- DXF colorization

## Files
- `/Users/davec/usr/bin/dxf-colorize`
- `/Users/davec/.hermes/images/upload_20260926_161114_1.png`

_Importance: 5 · Confidence: 1_
