---
type: file_edit
title: Add dynamic MSG_NUM substitution before HTML write
description: /tmp/build_court_document.py
resource: agentmemory://observation/obs_mu5pj0mh_9062fb3b8d7b
tags: ["placeholder substitution", "HTML document generation", "file_edit"]
timestamp: 2026-09-17T15:51:28.741770+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 4
confidence: 1
---
# Summary

A single placeholder substitution was added so the generated court-ready HTML file reflects the dynamic message number instead of a literal placeholder. This ensures the output document contains the correct message count before being written to disk.

## Facts
- Inserted `html = html.replace("MSG_NUM_PLACEHOLDER", str(msg_num))` before writing the output HTML file.
- Output file path unchanged: /Users/davec/Downloads/Eviction/james_west_evidence_court_ready.html.
- Lint passed; patch applied successfully.

## Concepts
- placeholder substitution
- HTML document generation

## Files
- `/tmp/build_court_document.py`

_Importance: 4 · Confidence: 1_
