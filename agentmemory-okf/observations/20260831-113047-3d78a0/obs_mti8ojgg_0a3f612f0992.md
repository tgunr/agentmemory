---
type: FileRead
title: Read grok_to_okf.py render and manifest functions
description: Lines 114-188 of 281 in /Users/davec/.hermes/scripts/grok_to_okf.py
resource: agentmemory://observation/obs_mti8ojgg_0a3f612f0992
tags: ["Grok conversation export", "OKF markdown conversion", "YAML frontmatter", "Import manifest deduplication", "全量历史导出去重", "fileread"]
timestamp: 2026-09-01T05:41:10.908538+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 5
confidence: 1
---
# Summary

Read the middle section of grok_to_okf.py, revealing the render() function that transforms a Grok conversation object into OKF-flavored markdown with YAML frontmatter, and the start of load_manifest() which provides deduplication for full-history Grok exports. The script tracks imported conversation IDs in a manifest JSON to avoid re-importing conversations that appear in every export.

## Facts
- File: /Users/davec/.hermes/scripts/grok_to_okf.py, 281 total lines, 10268 bytes
- render(conv, project_names) converts one Grok conversation to OKF markdown, returns (filename, content) or None
- Returns None if conversation has no responses; otherwise linearizes via linear_thread(meta, responses)
- Filename format: grok__{cid}.md
- YAML frontmatter includes: type, title, description, resource (grok://conversation/{cid}), tags, timestamp, session_id, source, optional model
- Tags always include "conversation" and "grok"; adds "grok-project:{slug}" when project_id exists in project_names
- Body lists session ID, source, model, started time, message count, then each message with 🤖/👤 icon and optional timestamp
- MANIFEST constant: ~/data/consolidated-okf/import-manifest.json
- load_manifest() implements full-history-export guard: Grok exports contain ALL conversations every time; manifest records imported conversation IDs per import run with date; new exports are diffed against it
- Output was truncated; hint says use offset=189 to continue reading

## Concepts
- Grok conversation export
- OKF markdown conversion
- YAML frontmatter
- Import manifest deduplication
- 全量历史导出去重

## Files
- `/Users/davec/.hermes/scripts/grok_to_okf.py`

_Importance: 5 · Confidence: 1_
