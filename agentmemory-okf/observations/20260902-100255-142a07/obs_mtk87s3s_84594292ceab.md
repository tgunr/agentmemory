---
type: CommandRun
title: Himalaya email search fails on bare query "anker"
description: himalaya envelope list --account default anker
resource: agentmemory://observation/obs_mtk87s3s_84594292ceab
tags: ["himalaya CLI", "email search query syntax", "commandrun"]
timestamp: 2026-09-02T15:03:41.317113+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 3
confidence: 1
---
# Summary

The himalaya CLI rejected the bare search term "anker" because its query grammar expects structured syntax (e.g., an `after` clause). The user needs to use proper himalaya query syntax to search emails.

## Facts
- Command: himalaya envelope list --account default anker
- Error: cannot parse search emails query `anker`
- Parse error at query:1:2 — found `n` expected `after`
- Exit code 0 despite error reported

## Concepts
- himalaya CLI
- email search query syntax

_Importance: 3 · Confidence: 1_
