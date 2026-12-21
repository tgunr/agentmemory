---
type: Search
title: Skill directory search returns zero results
description: post_tool_call hook after search_files in ~/.hermes/skills
resource: agentmemory://observation/obs_mu5hvwn1_73daf985aae4
tags: ["file search", "skills directory", "artifact discovery", "Hermes", "search"]
timestamp: 2026-09-17T12:17:33.175108+00:00
source: agentmemory
session_id: 20260913_133442_df14f6
importance: 2
confidence: 1
---
# Summary

A file search was executed in the Hermes skills directory looking for documents, receipts, logs, evidence, exports, SQLite databases, or chat.db files. The search returned zero results, indicating no such skill artifacts exist in that location. This suggests the skills directory may be empty or uses different naming conventions than expected.

## Facts
- Tool used: search_files
- Search path: ~/.hermes/skills
- Search pattern: document|draft|receipt|log|evidence|export|sqlite|chat\.db
- Total count returned: 0
- Hook: post_tool_call

## Concepts
- file search
- skills directory
- artifact discovery
- Hermes

## Files
- `~/.hermes/skills`

_Importance: 2 · Confidence: 1_
