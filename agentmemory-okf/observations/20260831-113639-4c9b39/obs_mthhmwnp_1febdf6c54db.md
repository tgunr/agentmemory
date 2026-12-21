---
type: Search
title: Source detection logic in okf_to_agentmemory.py
description: grep revealed hermes__/kilo__ prefix-based source attribution
resource: agentmemory://observation/obs_mthhmwnp_1febdf6c54db
tags: ["source detection", "hermes__ prefix", "kilo__ prefix", "agent memory consolidation", "search"]
timestamp: 2026-08-31T17:04:05.073357+00:00
source: agentmemory
session_id: 20260831_113639_4c9b39
importance: 5
confidence: 1
---
# Summary

A grep search of okf_to_agentmemory.py revealed how conversation source attribution works: files prefixed with hermes__ or kilo__ are classified by that prefix, otherwise frontmatter source/tags are used. The detected source drives concept tagging and memory file headers.

## Facts
- File: ~/.hermes/scripts/okf_to_agentmemory.py
- detect_source(fname, meta) at line 88 determines source via filename prefix (hermes__ or kilo__), falling back to meta.get("source")
- Line 91 checks fname.startswith("hermes__"), line 93 checks fname.startswith("kilo__"), line 95 uses meta.get("source") as fallback
- Line 107 calls source = detect_source(os.path.basename(doc_path), meta)
- Line 111 builds concepts: ["okf", f"okf-{source}", source]
- Line 116 writes content header including source: {source} and session_id
- Line 7 notes conversations are tagged with source (hermes|kilo) and project
- Line 85: return meta.get("resource")

## Concepts
- source detection
- hermes__ prefix
- kilo__ prefix
- agent memory consolidation

## Files
- `~/.hermes/scripts/okf_to_agentmemory.py`

_Importance: 5 · Confidence: 1_
