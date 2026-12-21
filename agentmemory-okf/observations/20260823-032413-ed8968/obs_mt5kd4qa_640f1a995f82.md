---
type: FileRead
title: OKF bridge exporter reads AgentMemory export JSON (partial)
description: /Volumes/AI/agentmemory-kilo-hooks/okf_bridge.py lines 1-60 of 282
resource: agentmemory://observation/obs_mt5kd4qa_640f1a995f82
tags: ["OKF exporter", "AgentMemory to OKF conversion", "YAML frontmatter markdown", "Knowledge Bundle", "TYPE_MAP", "slugify", "fileread"]
timestamp: 2026-08-23T08:47:13.712012+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 4
confidence: 1
---
# Summary

The agent read the first 60 lines of okf_bridge.py, an exporter that transforms AgentMemory export JSON into an OKF v0.1 compliant Knowledge Bundle. The script maps AgentMemory observation types to OKF types via TYPE_MAP, generates slugs for concept documents, and groups observations by session while also emitting flat per-observation concept docs. Because the file is 282 lines and only the header/type-mapping portion was returned, the core export and file-writing logic remains unread.

## Facts
- okf_bridge.py converts AgentMemory's native /agentmemory/export JSON into an OKF v0.1 Knowledge Bundle of markdown files with YAML frontmatter
- OKF spec requires exactly one field per concept: `type`; all other fields are optional
- TYPE_MAP maps 9 AgentMemory types to OKF types: search->Search, web_fetch->WebFetch, file_read->FileRead, command_run->CommandRun, error->Error, notification->Notification, other->Observation, fact->Fact, memory->Memory
- okf_type() defaults unknown/empty AgentMemory types to "Observation"
- slugify() creates URL-safe filenames, lowercased, max length 60, separators collapsed to hyphens
- CLI usage: python3 okf_bridge.py --export /path/to/export.json --out /path/to/bundle [--quiet]
- File is 282 lines total, 10898 bytes; read returned lines 1-60 and was truncated

## Concepts
- OKF exporter
- AgentMemory to OKF conversion
- YAML frontmatter markdown
- Knowledge Bundle
- TYPE_MAP
- slugify

## Files
- `/Volumes/AI/agentmemory-kilo-hooks/okf_bridge.py`

_Importance: 4 · Confidence: 1_
