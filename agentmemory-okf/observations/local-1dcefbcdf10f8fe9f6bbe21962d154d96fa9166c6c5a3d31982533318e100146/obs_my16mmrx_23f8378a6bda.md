---
type: Observation
title: Loaded productivity-tools skill documentation
description: Skill overview covering email, Google Workspace, Notion, Obsidian, PDF/OCR, maps, Airtable, PowerPoint, and Teams
resource: agentmemory://observation/obs_my16mmrx_23f8378a6bda
tags: ["productivity integrations", "Himalaya email CLI", "RFC 8058 one-click unsubscribe", "Google Workspace gws CLI", "Notion ntn CLI", "Obsidian vault", "nano-pdf", "OCR document extraction (pymupdf, marker-pdf)", "observation"]
timestamp: 2026-12-24T06:30:09.357831+00:00
source: agentmemory
session_id: local-1dcefbcdf10f8fe9f6bbe21962d154d96fa9166c6c5a3d31982533318e100146
importance: 3
confidence: 1
---
# Summary

The agent loaded the productivity-tools skill to discover available integrations for email, office suites, document conversion, and media tasks. The skill bundles many reference guides, each with a decision guide mapping user goals to the right tool. This gives the agent a lookup table for choosing the correct productivity workflow in future tasks.

## Facts
- Skill name: productivity-tools, version 1.0.0, author Hermes Agent, license MIT, tags include productivity, email, Google, Notion, Obsidian, PDF, OCR, maps, Airtable
- Email section uses Himalaya CLI for IMAP/SMTP read/send/search; separate email-unsubscribing reference covers RFC 8058 one-click, Klaviyo form POST, and browser click-through methods
- Google Workspace access via gws CLI or Python API for Gmail, Calendar, Drive, Docs, Sheets
- Notion via ntn CLI (pages, databases, markdown export, Workers); Obsidian vault notes/links/metadata/templates
- PDF editing via nano-pdf CLI with natural-language prompts; OCR/document extraction via pymupdf and marker-pdf
- Markdown/HTML to PDF deliverable uses headless Chrome with inline CSS, notes print-to-pdf flags and a pandoc stylesheet trap, delivered with MEDIA:
- Maps/geocoding uses OpenStreetMap/OSRM; image analysis covers OCR, objects, measurements, and rectangular face detection in package/box photos
- Airtable is noted as currently unused in this environment; PowerPoint and Teams meeting pipeline sections also documented

## Concepts
- productivity integrations
- Himalaya email CLI
- RFC 8058 one-click unsubscribe
- Google Workspace gws CLI
- Notion ntn CLI
- Obsidian vault
- nano-pdf
- OCR document extraction (pymupdf, marker-pdf)
- headless Chrome PDF generation
- OpenStreetMap/OSRM geocoding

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
