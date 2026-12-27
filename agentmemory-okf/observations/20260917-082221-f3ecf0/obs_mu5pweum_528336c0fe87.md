---
type: subagent
title: Viewed legal-evidence-documents skill definition
description: Skill for building court-ready evidence packages from iMessage/text exports
resource: agentmemory://observation/obs_mu5pweum_528336c0fe87
tags: ["iMessage export", "court evidence documentation", "chronological transcript", "deterioration narrative", "HTML-to-PDF generation", "Apple epoch timestamp conversion", "verbatim text preservation", "subagent"]
timestamp: 2026-09-17T16:01:53.707318+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 5
confidence: 1
---
# Summary

The agent viewed the legal-evidence-documents skill, which defines an end-to-end procedure for building print-ready court evidence packages from iMessage/text message exports. The skill covers message export, chronological parsing, real-time message appending, deterioration narratives, HTML generation, and PDF conversion, with strict verbatim preservation and Texas property code citations.

## Facts
- Skill name: legal-evidence-documents; path: legal/legal-evidence-documents/SKILL.md
- Skill directory: /Users/davec/.hermes/skills/legal/legal-evidence-documents
- Procedure: export via imessage-exporter -f txt, parse raw export into chronological markdown, append real-time messages before end-of-transcript marker, build 3–6 phase deterioration narrative, generate print-ready HTML, convert to PDF via Chrome headless
- Output location: ~/Downloads/<Case>/ for markdown sources and PDFs; print protocol requires 2 copies
- Apple epoch conversion: unix = apple_ts_ns / 1e9 + 978307200; cutoff = (unix_ts - 978307200) * 1e9
- Cites Texas Prop. Code §92.008/§92.0081; excludes lockout/utility-shutoff advice
- Verbatim preservation required: keep exact wording/typos, never correct grammar

## Concepts
- iMessage export
- court evidence documentation
- chronological transcript
- deterioration narrative
- HTML-to-PDF generation
- Apple epoch timestamp conversion
- verbatim text preservation

## Files
- `legal/legal-evidence-documents/SKILL.md`
- `/Users/davec/.hermes/skills/legal/legal-evidence-documents`

_Importance: 5 · Confidence: 1_
