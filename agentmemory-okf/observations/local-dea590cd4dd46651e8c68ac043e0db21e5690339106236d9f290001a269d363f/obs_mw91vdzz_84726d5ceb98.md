---
type: CommandRun
title: PyMuPDF import fails: No module named 'fitz'
description: Terminal command to render first 3 pages of VA_Family_Business_Guide_v2.pdf to PNG at 110 DPI
resource: agentmemory://observation/obs_mw91vdzz_84726d5ceb98
tags: ["PyMuPDF", "fitz module", "PDF rendering", "ModuleNotFoundError", "commandrun"]
timestamp: 2026-11-09T09:19:44.540695+00:00
source: agentmemory
session_id: local-dea590cd4dd46651e8c68ac043e0db21e5690339106236d9f290001a269d363f
importance: 4
confidence: 1
---
# Summary

A terminal command using Python and fitz (PyMuPDF) to convert the first three pages of a VA Family Business Guide PDF into PNG images failed because the fitz module is not installed. The reported exit_code 0 is misleading since it comes from the tail -5 pipe rather than the Python process itself. The command must be re-run without piping to obtain the real exit code.

## Facts
- Python command attempted to import fitz (PyMuPDF) and failed with ModuleNotFoundError: No module named 'fitz'
- Target PDF: /Users/davec/Downloads/VA_Family_Business_Guide_v2.pdf
- Planned output images: /tmp/va_pg1.png, /tmp/va_pg2.png, /tmp/va_pg3.png at dpi=110
- Reported exit_code 0 is from tail -5 pipe, not the Python command; the actual command failed
- Hint instructs to re-run without pipe to obtain the real exit code

## Concepts
- PyMuPDF
- fitz module
- PDF rendering
- ModuleNotFoundError

## Files
- `/Users/davec/Downloads/VA_Family_Business_Guide_v2.pdf`
- `/tmp/va_pg1.png`
- `/tmp/va_pg2.png`
- `/tmp/va_pg3.png`

_Importance: 4 · Confidence: 1_
