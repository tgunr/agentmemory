---
type: FileRead
title: Viewed productivity-tools skill documentation
description: Cron task loads productivity integration skill index
resource: agentmemory://observation/obs_mxuhjq4l_e48ea4f443ad
tags: ["productivity-tools skill", "Himalaya email CLI", "email unsubscribe", "Google Workspace integration", "Notion API", "Obsidian vault", "OCR and document extraction", "markdown to PDF", "fileread"]
timestamp: 2026-12-19T14:01:26.277204+00:00
source: agentmemory
session_id: local-ffc0546e88bfa4e7a44a53234e358909c2a282ae0eead25fd090708212402375
importance: 2
confidence: 1
---
# Summary

A scheduled cron task invoked skill_view to load the productivity-tools skill index, which maps productivity integrations (email, Google Workspace, Notion, Obsidian, maps, PDF, OCR, image analysis, Airtable, PowerPoint, Teams) to individual reference files. The skill provides a decision guide for selecting the correct reference, but the output was truncated before the full table and section details completed. This is routine skill discovery, likely to determine which productivity capability the task should use.

## Facts
- Tool: skill_view with input name "productivity-tools"; status ok, duration 640ms, no error
- Skill version 1.0.0, author Hermes Agent, MIT license
- Tags: productivity, email, Google, Notion, Obsidian, PDF, OCR, maps, Airtable
- Email sections: Himalaya CLI (IMAP/SMTP) and email-unsubscribe (Apple Mail selection + RFC 8058 one-click, Klaviyo form POST, browser click-through; AppleScript `source of msg` for headers, HTML-body link fallback)
- Google Workspace via `gws` CLI or Python API for Gmail, Calendar, Drive, Docs, Sheets
- Notion API via `ntn` CLI: pages, databases, markdown export, Workers integration
- Maps/geocoding and routing via OpenStreetMap/OSRM
- PDF editing via nano-pdf CLI using natural language prompts
- OCR/document extraction via pymupdf and marker-pdf
- Markdown/HTML-to-PDF deliverable via headless Chrome with inline CSS; covers print-to-pdf flags, pandoc stylesheet trap, and delivering files with `MEDIA:`
- Image analysis/OCR covers text extraction, object detection, measurements, bounding boxes, and rectangular face detection
- Airtable integration exists but is noted as currently unused in this environment
- PowerPoint generation/manipulation and Teams meeting pipeline automation also covered
- Skill includes a decision guide table mapping user intent to reference files
- Observation tied to cron task id cron:a9b330e497a5:7c145c32e7424433b63509ddf6badf80

## Concepts
- productivity-tools skill
- Himalaya email CLI
- email unsubscribe
- Google Workspace integration
- Notion API
- Obsidian vault
- OCR and document extraction
- markdown to PDF
- nano-pdf
- geocoding and routing
- skill decision guide
- skill_view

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

_Importance: 2 · Confidence: 1_
