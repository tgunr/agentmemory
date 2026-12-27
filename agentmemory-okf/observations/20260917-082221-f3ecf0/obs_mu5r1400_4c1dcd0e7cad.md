---
type: discovery
title: Viewed legal-evidence-documents skill
description: Skill for building court-ready evidence packages from iMessage/text exports
resource: agentmemory://observation/obs_mu5r1400_4c1dcd0e7cad
tags: ["iMessage export", "legal evidence documentation", "HTML to PDF conversion", "Apple timestamp epoch", "discovery"]
timestamp: 2026-09-17T16:33:32.541803+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 4
confidence: 1
---
# Summary

The agent viewed the legal-evidence-documents skill, which defines a procedure for building court-ready evidence packages from iMessage/text message exports. The skill covers export with imessage-exporter, chronological markdown parsing, deterioration narratives, print-ready HTML generation, and Chrome headless PDF conversion, with specific rules about verbatim preservation, Apple timestamp epoch math, and end-of-transcript marker placement.

## Facts
- Skill name: legal-evidence-documents; builds print-ready evidence packages from text/iMessage exports for court
- Skill path: legal/legal-evidence-documents/SKILL.md; directory: /Users/davec/.hermes/skills/legal/legal-evidence-documents
- Uses imessage-exporter -f txt with -t for targets and -s/-e for date range to preserve attributedBody text
- Apple epoch conversion: unix = apple_ts_ns / 1e9 + 978307200; cutoff = (unix_ts - 978307200) * 1e9
- End-of-transcript marker: new messages must be inserted before *End of transcript*, not after
- PDF generation via Chrome headless: --headless --print-to-pdf --print-to-pdf-no-header
- Output location: ~/Downloads/<Case>/ for markdown sources and PDFs; 2 copies of everything
- Cites Texas Prop. Code §92.008/§92.0081; excludes lockout/utility-shutoff self-help advice
- Verbatim text preservation required; never correct user/tenant grammar or typos

## Concepts
- iMessage export
- legal evidence documentation
- HTML to PDF conversion
- Apple timestamp epoch

## Files
- `legal/legal-evidence-documents/SKILL.md`
- `references/print-ready-html.md`

_Importance: 4 · Confidence: 1_
