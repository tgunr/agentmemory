---
type: CommandRun
title: Chrome headless PDF export of eviction evidence
description: Converted a court-ready HTML file to PDF with macOS Google Chrome headless mode.
resource: agentmemory://observation/obs_mu5pb9hu_006b0e44a181
tags: ["headless Chrome PDF generation", "Chrome print-to-pdf-no-header", "macOS Chrome errors", "court evidence document", "commandrun"]
timestamp: 2026-09-17T15:45:26.962632+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 5
confidence: 1
---
# Summary

Headless Chrome was run to print an eviction evidence HTML file into a PDF for court use. The logged Chrome errors appear to be background macOS/browser noise, but the truncated output means the generated PDF's success is not explicitly confirmed.

## Facts
- Command used /Applications/Google Chrome.app/Contents/MacOS/Google Chrome with --headless --print-to-pdf and --print-to-pdf-no-header.
- Input HTML was /Users/davec/Downloads/Eviction/james_west_evidence_court_ready.html; output PDF was /Users/davec/Downloads/Eviction/james_west_evidence_court_ready.pdf.
- stderr logged Keychain interaction failure errSecInteractionNotAllowed (-25308), password encryption unavailable, multiple CVDisplayLinkCreateWithCGDisplay failures (-6670), and a warning about loading the allocator multiple times.
- The visible output was truncated, so no explicit exit code or confirmation of successful PDF creation is available.

## Concepts
- headless Chrome PDF generation
- Chrome print-to-pdf-no-header
- macOS Chrome errors
- court evidence document

## Files
- `/Users/davec/Downloads/Eviction/james_west_evidence_court_ready.html`
- `/Users/davec/Downloads/Eviction/james_west_evidence_court_ready.pdf`

_Importance: 5 · Confidence: 1_
