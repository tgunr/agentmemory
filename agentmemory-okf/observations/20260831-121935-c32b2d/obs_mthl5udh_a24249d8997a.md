---
type: FileRead
title: OKF converter memory extraction logic
description: Read lines 77-161 of okf_to_agentmemory.py
resource: agentmemory://observation/obs_mthl5udh_a24249d8997a
tags: ["OKF memory conversion", "Agent Memory API", "Python urllib retry", "source detection", "fileread"]
timestamp: 2026-08-31T18:42:47.423633+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 3
confidence: 1
---
# Summary

The script converts OKF conversation documents into Agent Memory entries. The read covered source detection, payload construction, and the retrying HTTP POST path. This matters because it defines how sessions are deduplicated and how project context is attached.

## Facts
- extract_project() parses the **CWD:** line from body and returns that path; if only **Task ID:** is present it returns None for kilo tasks; otherwise it returns meta["resource"].
- KNOWN_SOURCES is the tuple ("hermes", "kilo", "abacus", "grok", "chatgpt", "claude").
- detect_source() first takes the filename prefix before "__" and accepts it if in KNOWN_SOURCES, then falls back to frontmatter source, then to tags containing a known source, otherwise returns "unknown".
- build_memory() creates concepts ["okf", "okf-{source}", source] plus the project when present, trims the body to the first 4000 characters, and returns payload plus the stable id "okf:{doc filename}".
- The payload includes content, type "conversation", concepts, ttlDays 0, and project only when non-empty because Agent Memory rejects an empty project string.
- post_remember() POSTs JSON to {url}/agentmemory/remember with a Bearer secret and retries 3 times with sleeps of 2.0, 4.0, and 6.0 seconds, treating 200/201 as success and storing the last error body truncated to 200 characters.
- main() is defined with argparse and a --bundle argument defaulting to DEFAULT_BUNDLE; the file has 248 total lines.

## Concepts
- OKF memory conversion
- Agent Memory API
- Python urllib retry
- source detection

## Files
- `/Users/davec/.hermes/scripts/okf_to_agentmemory.py`

_Importance: 3 · Confidence: 1_
