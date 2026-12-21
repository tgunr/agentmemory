---
type: FileRead
title: Read okf_to_agentmemory.py lines 85-114
description: /Users/davec/.hermes/scripts/okf_to_agentmemory.py
resource: agentmemory://observation/obs_mthhn5xk_b915dcc1c96e
tags: ["OKF to AgentMemory conversion", "source detection (hermes/kilo)", "memory building", "fileread"]
timestamp: 2026-08-31T17:04:17.091248+00:00
source: agentmemory
session_id: 20260831_113639_4c9b39
importance: 5
confidence: 1
---
# Summary

Read portion of okf_to_agentmemory.py showing source detection and memory building logic. The script converts OKF documents into agent memory records, tagging concepts by source (hermes/kilo/unknown) and project, truncating body text to ~4000 characters for storage. File is 247 lines total; this read was truncated at line 114.

## Facts
- File has 247 total lines, 8917 bytes; read showed lines 85-114, truncated
- detect_source(fname, meta) detects source from filename prefix "hermes__"/"kilo__", else meta source/tags, else "unknown"
- build_memory(doc_path, body, meta) builds memory: source via detect_source, title, session_id, project via extract_project, concepts ["okf", f"okf-{source}", source, project]
- Body is trimmed to first ~4000 chars for AM narrative storage
- Read hint: use offset=115 to continue

## Concepts
- OKF to AgentMemory conversion
- source detection (hermes/kilo)
- memory building

## Files
- `/Users/davec/.hermes/scripts/okf_to_agentmemory.py`

_Importance: 5 · Confidence: 1_
