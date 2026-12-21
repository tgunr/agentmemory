---
type: FileRead
title: Loaded productivity-tools skill overview
description: Hermes skill index covering productivity integrations and reference files
resource: agentmemory://observation/obs_mvzbu1at_69983dd0942e
tags: ["productivity integrations", "Himalaya email CLI", "Google Workspace gws CLI", "Notion API", "Obsidian vault", "geocoding / OpenStreetMap / OSRM", "nano-pdf", "OCR / pymupdf / marker-pdf", "fileread"]
timestamp: 2026-11-02T14:00:55.824539+00:00
source: agentmemory
session_id: local-b2dcb2f537fa00bc626b3d85c154de6590c84951127b801d9e48c0c3cf23a913
importance: 3
confidence: 1
---
# Summary

The productivity-tools skill was viewed to review available productivity integration options and their reference documents. It acts as a decision guide mapping user intents (email, Google Workspace, Notion, Obsidian, maps, PDF/OCR, Airtable, PowerPoint, Teams) to specific reference files.

## Facts
- Skill name: productivity-tools, version 1.0.0, author Hermes Agent, license MIT
- Skill path: productivity/productivity-tools/SKILL.md; skill_dir: /Users/davec/.hermes/skills/productivity/productivity-tools
- Reference files cover: himalaya (email CLI), email-unsubscribe, google-workspace, notion, obsidian, maps, nano-pdf, ocr-and-documents, image-analysis-and-ocr, airtable, powerpoint, teams-meeting-pipeline
- himalaya is a CLI email client for IMAP/SMTP; gws CLI or Python API for Google Workspace; ntn CLI for Notion API
- Email unsubscribing uses Apple Mail selection + RFC 8058 one-click, Klaviyo form POST, or browser click-through; AppleScript 'source of msg' for header extraction
- Maps/geocoding uses OpenStreetMap/OSRM; PDF editing uses nano-pdf CLI with natural-language prompts; OCR uses pymupdf and marker-pdf
- Farsi vs Arabic script discrimination relies on script-specific letters (پ چ ژ گ, Persian-Indic digits), Tesseract fas vs ara confidence duel, scene-cut stabilization, high-bitrate rescoring
- Airtable integration noted as currently unused in this environment
- Output was truncated after linked_files.references

## Concepts
- productivity integrations
- Himalaya email CLI
- Google Workspace gws CLI
- Notion API
- Obsidian vault
- geocoding / OpenStreetMap / OSRM
- nano-pdf
- OCR / pymupdf / marker-pdf
- Arabic-script OCR / Farsi
- email unsubscribe RFC 8058
- Teams meeting automation

## Files
- `productivity/productivity-tools/SKILL.md`
- `/Users/davec/.hermes/skills/productivity/productivity-tools`

_Importance: 3 · Confidence: 1_
