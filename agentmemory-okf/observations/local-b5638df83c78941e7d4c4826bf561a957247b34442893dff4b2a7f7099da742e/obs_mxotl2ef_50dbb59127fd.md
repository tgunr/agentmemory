---
type: Error
title: Code execution failed: FileNotFoundError
description: Attempted to redact tokens from an observation file
resource: agentmemory://observation/obs_mxotl2ef_50dbb59127fd
tags: ["token redaction", "file handling error", "data scrubbing", "error"]
timestamp: 2026-12-15T14:51:47.175803+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 4
confidence: 1
---
# Summary

An attempt to run a Python script for redacting leaked Hugging Face tokens within a specific observation markdown file failed because the target file does not exist at the specified path.

## Facts
- The script attempted to read tokens from /tmp/hf-leaked.tokens
- The script failed while trying to open /tmp/am-scrub/agentmemory/agentmemory-okf/observations/20260813-060234-69d0f6/obs_mt2xxaj9_8e4cc376d606.md
- Error: [Errno 2] No such file or directory

## Concepts
- token redaction
- file handling error
- data scrubbing

## Files
- `/tmp/hf-leaked.tokens`
- `/tmp/am-scrub/agentmemory/agentmemory-okf/observations/20260813-060234-69d0f6/obs_mt2xxaj9_8e4cc376d606.md`

_Importance: 4 · Confidence: 1_
