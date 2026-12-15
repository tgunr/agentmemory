---
type: file_write
title: Update workspace context and roster references
description: Documenting Agents-tab architecture and section/bot distinctions
resource: agentmemory://observation/obs_mxmwo7wf_08a3f1cc959c
tags: ["agent architecture", "state management", "UI/UX mental models", "roster organization", "file_write"]
timestamp: 2026-12-14T06:42:40.767107+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 7
confidence: 1
---
# Summary

Updated the workspace context and created a detailed reference file `references/roster-and-sections.md`. This clarifies the architectural distinction between bots (workers) and sections (visual groupings) to prevent user confusion regarding file storage.

## Facts
- Bots are workers containing model, skills, memory, and sessions, stored in `~/.hermes/profiles/<name>/`
- Sections are visual headings in the roster, not filesystem folders; membership is stored in `ui_meta` within `profile.yaml`
- A bot belongs to exactly one section or is "Unassigned"
- Group chat state lives in plugin storage, while gateway connection state lives in `~/.hermes/gateway-connections.json`
- Files for bots should reside in project/working directories or the profile `workspace/`, not in sections

## Concepts
- agent architecture
- state management
- UI/UX mental models
- roster organization

## Files
- `references/roster-and-sections.md`

_Importance: 7 · Confidence: 1_
