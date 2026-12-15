---
type: discovery
title: Skill Discovery: legal-evidence-documents
description: Detailed procedure for generating court-ready evidence from message exports
resource: agentmemory://observation/obs_muzzqptx_472f68ec17fe
tags: ["imessage-exporter", "Apple epoch math", "verbatim text preservation", "Texas Property Code", "legal evidence documentation", "discovery"]
timestamp: 2026-10-08T20:30:29.431670+00:00
source: agentmemory
session_id: 20261008_110608_ccc00a
importance: 7
confidence: 1
---
# Summary

Discovered the technical protocol for building legal evidence documentation. This includes specific parsing rules, date math for Apple timestamps, and formatting requirements for court-ready PDFs to ensure evidentiary credibility.

## Facts
- Uses imessage-exporter to extract attributedBody text from Apple messages.
- Requires strict verbatim preservation of typos and grammar for legal integrity.
- Uses a specific Apple epoch math conversion: unix = apple_ts_ns / 1e9 + 978307200.
- Appends real-time messages BEFORE the end-of-transcript marker.
- Outputs are Markdown and PDF located in ~/Downloads/<Case>/.
- Avoids self-help advice; instead cites Texas Prop. Code §92.008/§92.0081.

## Concepts
- imessage-exporter
- Apple epoch math
- verbatim text preservation
- Texas Property Code
- legal evidence documentation

## Files
- `references/deterioration-narrative.md`

_Importance: 7 · Confidence: 1_
