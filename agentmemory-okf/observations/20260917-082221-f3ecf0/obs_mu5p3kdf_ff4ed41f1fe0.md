---
type: file_edit
title: Added iMessage evidence export row to macOS integrations skill table
description: SKILL.md table expanded with evidence export capability
resource: agentmemory://observation/obs_mu5p3kdf_ff4ed41f1fe0
tags: ["iMessage evidence export", "macOS integrations", "SKILL.md", "file_edit"]
timestamp: 2026-09-17T15:39:27.841192+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 4
confidence: 1
---
# Summary

A patch operation added a new documentation row for exporting full iMessage transcripts as court evidence to the macOS integrations skill table. The edit succeeded and the file now lists both standard iMessage sending and evidence export as separate capabilities.

## Facts
- Added table row "| Export full iMessage transcript / court evidence | imessage (evidence export) |" to /Users/davec/.hermes/skills/apple/macos-integrations/SKILL.md
- Patch tool returned success=true; diff confirms insertion after the existing iMessage row
- Lint was skipped because no linter is configured for .md files

## Concepts
- iMessage evidence export
- macOS integrations
- SKILL.md

## Files
- `/Users/davec/.hermes/skills/apple/macos-integrations/SKILL.md`

_Importance: 4 · Confidence: 1_
