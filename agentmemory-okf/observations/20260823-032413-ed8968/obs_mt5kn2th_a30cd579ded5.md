---
type: FileRead
title: Read OKF export bridge helper functions in okf_bridge.py
description: Inspecting helper code for slug-safe IDs, frontmatter generation, document writing, and the bundle build loop
resource: agentmemory://observation/obs_mt5kn2th_a30cd579ded5
tags: ["OKF bundle export", "AgentMemory", "Python slugify", "YAML frontmatter", "progressive disclosure index", "fileread"]
timestamp: 2026-08-23T08:54:57.792707+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 2
confidence: 1
---
# Summary

The read inspected helper functions in okf_bridge.py that convert AgentMemory export data into OKF markdown documents. The code defines deterministic ID slugging, YAML frontmatter serialization, safe file writes, and the main build loop that emits session and observation pages plus a root index. This matters for understanding the export bundle's structure and output conventions.

## Facts
- safe_id(s) returns slugify(s, 80) to produce file-safe concept IDs derived from paths without .md.
- fm(**fields) builds YAML frontmatter between --- delimiters; skips None and empty lists, serializes list values as comma-separated quoted items, booleans as true/false, and appends a trailing newline.
- write_doc(out_dir, rel_path, content) creates parent directories and writes UTF-8, ensuring a trailing newline if missing.
- iso_now() returns current UTC time formatted as %Y-%m-%dT%H:%M:%SZ.
- build(export, out_dir) reads export keys sessions, observations (sessionId to observation list), memories, and graphNodes, and tracks stats for sessions, observations, memories, and index_entries.
- Sessions are written to sessions/{sslug}.md with frontmatter type Session, title Session {sid}, resource agentmemory://session/{sid}, tags including session and status, timestamp, source agentmemory, and session_id; body lists project, cwd, status, observation count, start/update times, and observation links.
- Observation links target observations/{sslug}/{oid}.md and are embedded in a root index.md using progressive disclosure, alongside a root heading noting the AgentMemory export and OKF version.

## Concepts
- OKF bundle export
- AgentMemory
- Python slugify
- YAML frontmatter
- progressive disclosure index

## Files
- `/Volumes/AI/agentmemory-kilo-hooks/okf_bridge.py`

_Importance: 2 · Confidence: 1_
