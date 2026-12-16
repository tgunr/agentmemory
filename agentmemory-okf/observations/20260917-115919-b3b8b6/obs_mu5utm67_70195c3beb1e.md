---
type: discovery
title: Skill Discovery: legal-evidence-documents
description: View definition of legal evidence document generation skill
resource: agentmemory://observation/obs_mu5utm67_70195c3beb1e
tags: ["imessage-exporter", "legal evidence documentation", "Apple epoch math", "PDF generation", "verbatim text preservation", "discovery"]
timestamp: 2026-09-17T18:19:41.306563+00:00
source: agentmemory
session_id: 20260917_115919_b3b8b6
importance: 5
confidence: 1
---
# Summary

The system retrieved the detailed procedure for the 'legal-evidence-documents' skill. This skill covers the end-to-end workflow of parsing iMessage exports, building deterioration narratives, and generating print-ready PDFs for legal proceedings.

## Facts
- Skill uses imessage-exporter to generate court-ready evidence from iMessage/text exports.
- Requires verbatim preservation of typos and exact wording.
- Output location is ~/Downloads/<Case>/.
- Uses Chrome headless for PDF generation with specific CSS for print readiness.
- Mandatory logic for Apple epoch math: unix = apple_ts_ns / 1e9 + 978307200.
- Specific handling for group-chat exports which require manual merging.

## Concepts
- imessage-exporter
- legal evidence documentation
- Apple epoch math
- PDF generation
- verbatim text preservation

## Files
- `~/Downloads/<Case>/<file>`

_Importance: 5 · Confidence: 1_
