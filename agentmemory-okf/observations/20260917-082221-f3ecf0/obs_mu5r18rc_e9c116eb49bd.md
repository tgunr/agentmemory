---
type: FileRead
title: Print-Ready HTML Template for Court Documents
description: legal-evidence-documents skill reference
resource: agentmemory://observation/obs_mu5r18rc_e9c116eb49bd
tags: ["print-ready HTML", "court document template", "legal evidence", "CSS pagination", "build_court_document.py", "fileread"]
timestamp: 2026-09-17T16:33:38.708260+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 4
confidence: 1
---
# Summary

The agent viewed a skill reference containing a print-ready HTML template for assembling court evidence documents. It defines styling, pagination, transcript formatting rules, and section ordering for a Montgomery County, Texas small claims case pipeline.

## Facts
- Template references build_court_document.py pipeline that reads consolidated transcript markdown and evidence summary markdown
- Cover page metadata: Montgomery County JP Precinct 1, 300 S. Danville, 936-539-7801; James West landlord-tenant small claims case
- CSS uses @page letter size with bottom-center page numbers, Times New Roman 11pt body font
- Message format: 4-digit zero-padded line numbers, timestamp L/T: text pattern, group chat annotation support
- Document section order: cover page, TOC, narrative, chronological transcript, evidence summary by topic, financial summary, legal exhibits, end marker
- Source data: 366 messages, March 14 - September 17, 2026, from macOS Messages via imessage-exporter

## Concepts
- print-ready HTML
- court document template
- legal evidence
- CSS pagination
- build_court_document.py

## Files
- `references/print-ready-html.md`

_Importance: 4 · Confidence: 1_
