---
type: FileRead
title: Viewed productivity-tools skill
description: Loaded skill catalog of productivity integrations (email, Google, Notion, Obsidian, PDF, OCR, maps)
resource: agentmemory://observation/obs_mx3eafhr_e88bb96f180c
tags: ["productivity tools skill", "skill routing / decision guide", "Himalaya CLI email", "Google Workspace gws CLI", "Notion ntn CLI", "Obsidian vault", "geocoding with OpenStreetMap/OSRM", "nano-pdf editing", "fileread"]
timestamp: 2026-11-30T15:00:26.991161+00:00
source: agentmemory
session_id: local-a204863e4102f73f25bbfdeed3a73e667a3cee37c2e83ac80758e29be0bcb067
importance: 3
confidence: 1
---
# Summary

A cron-triggered task invoked the productivity-tools skill to learn which integration guides are available. The skill acts as an index: each productivity domain (email, Google Workspace, Notion, Obsidian, maps, PDF editing, OCR, image analysis, Airtable, PowerPoint, Teams meetings) has its own reference file, plus a decision guide for picking the right one. This matters because it defines the routing table for all subsequent productivity-related tool use in this environment.

## Facts
- skill_view called with name "productivity-tools"; status ok, no error, 399 ms
- Skill version 1.0.0, author "Hermes Agent", license MIT
- Tags: productivity, email, Google, Notion, Obsidian, PDF, OCR, maps, Airtable
- Sections map to reference files: himalaya.md (IMAP/SMTP CLI email), email-unsubscribe.md, google-workspace.md (gws CLI / Python API for Gmail, Calendar, Drive, Docs, Sheets), notion.md (ntn CLI), obsidian.md, maps.md (OpenStreetMap/OSRM geocoding, POIs, routes, timezones), nano-pdf.md, ocr-and-documents.md (pymupdf, marker-pdf), markdown-to-pdf.md (headless Chrome print-to-pdf, pandoc stylesheet trap, MEDIA: delivery), image-analysis-and-ocr.md, airtable.md (noted as currently unused in this environment), powerpoint.md, teams-meeting-pipeline.md
- Skill includes a decision-guide table mapping tasks to the appropriate reference file
- Email unsubscribe reference covers Apple Mail selection + RFC 8058 one-click, Klaviyo form POST, browser click-through, AppleScript "source of msg" header extraction, HTML-body link fallback
- Tool output was truncated mid decision guide at the image/face detection row

## Concepts
- productivity tools skill
- skill routing / decision guide
- Himalaya CLI email
- Google Workspace gws CLI
- Notion ntn CLI
- Obsidian vault
- geocoding with OpenStreetMap/OSRM
- nano-pdf editing
- OCR with pymupdf and marker-pdf
- markdown to PDF via headless Chrome
- RFC 8058 one-click unsubscribe
- Airtable API
- PowerPoint generation
- Teams meeting pipeline

## Files
- `references/himalaya.md`
- `references/email-unsubscribe.md`
- `references/google-workspace.md`
- `references/notion.md`
- `references/obsidian.md`
- `references/maps.md`
- `references/nano-pdf.md`
- `references/ocr-and-documents.md`
- `references/markdown-to-pdf.md`
- `references/image-analysis-and-ocr.md`
- `references/airtable.md`
- `references/powerpoint.md`
- `references/teams-meeting-pipeline.md`

_Importance: 3 · Confidence: 1_
