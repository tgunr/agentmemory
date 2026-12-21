---
type: FileRead
title: Read print-ready HTML template reference for legal evidence documents
description: Skill reference: references/print-ready-html.md from legal-evidence-documents skill
resource: agentmemory://observation/obs_mu5uzm3x_6be1d6102d97
tags: ["print-ready HTML template", "CSS @page paged media", "legal evidence documents", "court document formatting", "transcript formatting and line numbering", "message block CSS", "small claims court filing", "fileread"]
timestamp: 2026-09-17T18:24:21.163048+00:00
source: agentmemory
session_id: 20260917_115919_b3b8b6
importance: 3
confidence: 1
---
# Summary

Viewed the legal-evidence-documents skill reference for print-ready HTML, which specifies the court document template structure: cover page metadata, @page CSS pagination with page numbers, transcript line-number formatting rules, message block spacing CSS, and the required section ordering. This provides the formatting contract that the build_court_document.py-style pipeline must emit to produce a valid small-claims court document.

## Facts
- Template assumes a build_court_document.py-style pipeline that reads consolidated transcript markdown and evidence summary markdown, then injects them into the HTML template.
- Cover page metadata block includes: title "COMPLETE MESSAGES TRANSCRIPT & EVIDENCE", name James West — Montgomery County, Texas, landlord-tenant dispute / small claims, export date September 17, 2026, source macOS Messages database (imessage-exporter, attributedBody decoded), date range March 14, 2026 – September 17, 2026, 366 total messages, handles (redacted phone numbers and an email), prepared-by line, and case info (Montgomery County JP Precinct 1, 300 S. Danville, 936-539-7801).
- CSS pagination uses @page with size: letter, margins 1in 1in 1.2in 1in, and @bottom-center content: counter(page) in Times New Roman 10pt; body uses Times New Roman 11pt, line-height 1.35, color #000.
- Transcript formatting rules: strip headers/footers/tapback/attachment lines from raw export; each message as a div.message with a 4-digit zero-padded line-number span ([NNNN]) and a bold timestamp followed by L/T: text; group chat annotations formatted as "T (group chat, +handle1, +handle2): text".
- Message block CSS: .message margin 8pt 0, padding 4pt 12pt, line-height 1.5; adjacent .message gets a 0.5pt solid #e0e0e0 top border and 6pt padding-top. Without these rules messages render as a solid wall of text and the document fails its purpose.
- Section order: 1 Cover page, 2 Table of Contents, 3 Relationship Deterioration Narrative (if requested), 4 Chronological Transcript, 5 Evidence Summary by Topic, 6 Financial Summary, 7 Legal Exhibits, 8 End of Document marker.
- Skill file lives at /Users/davec/.hermes/skills/legal/legal-evidence-documents/references/print-ready-html.md.

## Concepts
- print-ready HTML template
- CSS @page paged media
- legal evidence documents
- court document formatting
- transcript formatting and line numbering
- message block CSS
- small claims court filing

## Files
- `references/print-ready-html.md`
- `/Users/davec/.hermes/skills/legal/legal-evidence-documents/references/print-ready-html.md`

_Importance: 3 · Confidence: 1_
