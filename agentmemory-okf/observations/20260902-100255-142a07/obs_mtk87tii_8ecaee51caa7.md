---
type: CommandRun
title: himalaya envelope list with bare keyword failed
description: Search query syntax requires field prefix
resource: agentmemory://observation/obs_mtk87tii_8ecaee51caa7
tags: ["himalaya CLI", "email search query syntax", "commandrun"]
timestamp: 2026-09-02T15:03:43.143316+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 3
confidence: 1
---
# Summary

The himalaya CLI rejected a bare `printhead` token as a search query. Queries must specify a field such as `subject printhead` or `body printhead` instead of a bare keyword.

## Facts
- Command: himalaya envelope list --account default printhead
- Error: cannot parse search emails query `printhead`
- Valid query fields: not, date, before, after, from, to, subject, body, flag, or nested filter
- Bare keyword without field prefix is invalid

## Concepts
- himalaya CLI
- email search query syntax

_Importance: 3 · Confidence: 1_
