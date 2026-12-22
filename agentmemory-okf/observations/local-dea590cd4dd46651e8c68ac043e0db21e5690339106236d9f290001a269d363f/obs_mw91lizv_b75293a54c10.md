---
type: CommandRun
title: Chrome headless HTML to PDF conversion
description: Converted /tmp/va_doc.html to VA_Family_Business_Guide.pdf
resource: agentmemory://observation/obs_mw91lizv_b75293a54c10
tags: ["headless Chrome", "HTML to PDF", "command line PDF generation", "commandrun"]
timestamp: 2026-11-09T09:12:04.456887+00:00
source: agentmemory
session_id: local-dea590cd4dd46651e8c68ac043e0db21e5690339106236d9f290001a269d363f
importance: 4
confidence: 1
---
# Summary

Chrome in headless mode rendered /tmp/va_doc.html to a PDF at the user's Downloads folder. Despite harmless macOS display link errors, the command succeeded, writing 120810 bytes (118K) to the output PDF.

## Facts
- Command ran Chrome headless with --print-to-pdf targeting /Users/davec/Downloads/VA_Family_Business_Guide.pdf
- Output: "120810 bytes written to file /Users/davec/Downloads/VA_Family_Business_Guide.pdf"
- File confirmed at 118K, owned by davec:staff, dated Nov 9 03:12
- Two non-fatal CVDisplayLinkCreateWithCGDisplay errors (CVReturn: -6670) logged, did not block PDF generation
- Exit code was 0

## Concepts
- headless Chrome
- HTML to PDF
- command line PDF generation

## Files
- `/tmp/va_doc.html`
- `/Users/davec/Downloads/VA_Family_Business_Guide.pdf`

_Importance: 4 · Confidence: 1_
