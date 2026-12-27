---
type: FileRead
title: Read okf_bridge.py AgentMemory-to-OKF exporter
description: /Volumes/AI/agentmemory-hooks/okf-bridge.py
resource: agentmemory://observation/obs_mu6ydvxd_57ce050988d8
tags: ["OKF exporter", "AgentMemory to OKF conversion", "YAML frontmatter markdown generation", "知識バンドル", "fileread"]
timestamp: 2026-09-18T12:47:12.094245+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

Read the okf_bridge.py exporter script, which converts AgentMemory export JSON into OKF-conformant knowledge bundles of markdown files with YAML frontmatter. It maps observation types to OKF types, groups observations by session while also emitting flat concept docs, and establishes cross-links between session and observation documents. This defines the bridge between AgentMemory's native storage and the OKF interchange format.

## Facts
- okf_bridge.py exports AgentMemory's native /agentmemory/export JSON (v0.9.27) to OKF Open Knowledge Format v0.1 bundles
- Output is a directory of markdown files with YAML frontmatter; each observation becomes a concept document
- OKF requires exactly one field per concept: `type`; TYPE_MAP maps AM types (search, web_fetch, file_read, command_run, error, notification, fact, memory) to OKF types
- Observations are keyed by sessionId; both per-session docs and flat per-observation concept docs are emitted with cross-links
- Key functions: okf_type, slugify, safe_id, fm (frontmatter builder), write_doc, iso_now, build (processes sessions/observations/memories/graphNodes)
- CLI usage: python3 okf_bridge.py --export /path/to/export.json --out /path/to/bundle [--quiet]

## Concepts
- OKF exporter
- AgentMemory to OKF conversion
- YAML frontmatter markdown generation
- 知識バンドル

## Files
- `/Volumes/AI/agentmemory-hooks/okf-bridge.py`

_Importance: 5 · Confidence: 1_
