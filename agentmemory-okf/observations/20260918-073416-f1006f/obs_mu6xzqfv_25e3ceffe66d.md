---
type: FileRead
title: Read okf-bridge.py build function (lines 84-153)
description: AgentMemory-to-OKF export bridge script
resource: agentmemory://observation/obs_mu6xzqfv_25e3ceffe66d
tags: ["OKF export bridge", "markdown frontmatter generation", "progressive disclosure index", "okf-bridge.py", "fileread"]
timestamp: 2026-09-18T12:36:11.801505+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

Read the middle section of okf-bridge.py, revealing the core build() function that converts AgentMemory export data into OKF markdown bundles. It generates session documents with frontmatter, observation cross-links, and a root index with progressive disclosure, while tracking export statistics.

## Facts
- File: /Volumes/AI/agentmemory-hooks/okf-bridge.py, 282 total lines, 10898 bytes, read lines 84-153 (truncated)
- write_doc(out_dir, rel_path, content) writes UTF-8 files, creates parent dirs, ensures trailing newline
- iso_now() returns current UTC timestamp in ISO format ending with Z
- build(export, out_dir) processes sessions, observations, memories, graphNodes from an export dict and tracks stats
- Sessions are written to sessions/{sslug}.md with frontmatter via fm() and links to per-session observation files
- Observation links use pattern observations/{sslug}/{oid}.md; root index.md uses progressive disclosure
- References helpers: safe_id(), okf_type(), fm(), and module constant OKF_VERSION

## Concepts
- OKF export bridge
- markdown frontmatter generation
- progressive disclosure index
- okf-bridge.py

## Files
- `/Volumes/AI/agentmemory-hooks/okf-bridge.py`

_Importance: 5 · Confidence: 1_
