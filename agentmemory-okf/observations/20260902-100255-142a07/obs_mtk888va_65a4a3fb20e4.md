---
type: CommandRun
title: Himalaya subject search query failed to parse
description: Envelope list command used invalid email search syntax
resource: agentmemory://observation/obs_mtk888va_65a4a3fb20e4
tags: ["Himalaya CLI", "email search query syntax", "commandrun"]
timestamp: 2026-09-02T15:04:03.043317+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 4
confidence: 1
---
# Summary

The attempted Himalaya email search failed because its query parser could not interpret `subject uv 1`. The query needs corrected Himalaya search syntax before retrying.

## Facts
- Command was `himalaya envelope list --account default subject "uv 1"`
- Himalaya returned "cannot parse search emails query `subject uv 1`"
- Parser expected `and`, `or`, or end of input after `subject`
- Command output exit code was 0 despite the parse error

## Concepts
- Himalaya CLI
- email search query syntax

_Importance: 4 · Confidence: 1_
