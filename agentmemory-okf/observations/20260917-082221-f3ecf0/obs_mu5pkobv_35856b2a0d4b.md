---
type: CommandRun
title: Headless Chrome HTML-to-PDF conversion
description: Eviction case evidence document rendered to court-ready PDF
resource: agentmemory://observation/obs_mu5pkobv_35856b2a0d4b
tags: ["headless Chrome", "HTML to PDF conversion", "macOS CVDisplayLink error", "commandrun"]
timestamp: 2026-09-17T15:52:46.115012+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 4
confidence: 1
---
# Summary

Headless Chrome rendered an eviction court evidence HTML file into a print-ready PDF with headers suppressed. Despite macOS display-link errors on stderr, the conversion completed successfully with exit code 0, producing a 704 KB PDF.

## Facts
- Command used headless Chrome to convert /Users/davec/Downloads/Eviction/james_west_evidence_court_ready.html to PDF
- Output written to /Users/davec/Downloads/Eviction/james_west_evidence_court_ready.pdf
- 704268 bytes written to the PDF file
- Exit code 0, conversion succeeded
- Non-fatal macOS CVDisplayLinkCreateWithCGDisplay errors logged to stderr

## Concepts
- headless Chrome
- HTML to PDF conversion
- macOS CVDisplayLink error

## Files
- `/Users/davec/Downloads/Eviction/james_west_evidence_court_ready.html`
- `/Users/davec/Downloads/Eviction/james_west_evidence_court_ready.pdf`

_Importance: 4 · Confidence: 1_
