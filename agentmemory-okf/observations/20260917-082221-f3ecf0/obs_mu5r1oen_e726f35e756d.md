---
type: file_edit
title: Add readability preference to legal evidence skill SKILL.md
description: Patched User Preferences section to require spaced message blocks in court-ready PDFs
resource: agentmemory://observation/obs_mu5r1oen_e726f35e756d
tags: ["legal document formatting", "PDF readability", "user preferences configuration", "file_edit"]
timestamp: 2026-09-17T16:33:58.985244+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 5
confidence: 1
---
# Summary

The patch tool appended a new Readability rule to the User Preferences (always-on) section of SKILL.md. It mandates spaced message blocks with visual containers and breathing room for court-ready PDFs, explicitly labeling jammed-together text as a defect. This constrains output formatting for legal evidence documents produced by this skill.

## Facts
- File edited: /Users/davec/.hermes/skills/legal/legal-evidence-documents/SKILL.md
- Added bullet: "- **Readability**: Court-ready PDFs must use spaced message blocks; jammed-together text is a defect, not acceptable output. Each message needs its own visual container with breathing room."
- Patch succeeded; diff shows one line added after the Financial evidence bullet and before the Pitfalls section
- Lint status: skipped (no linter for .md files)

## Concepts
- legal document formatting
- PDF readability
- user preferences configuration

## Files
- `/Users/davec/.hermes/skills/legal/legal-evidence-documents/SKILL.md`

_Importance: 5 · Confidence: 1_
