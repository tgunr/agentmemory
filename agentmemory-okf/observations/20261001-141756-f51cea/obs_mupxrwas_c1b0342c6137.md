---
type: file_write
title: Write script to extract and stage vector-flag hunk from cli.py patch
description: Created /tmp/hermes-split-cli.py to isolate a specific hunk and apply it to the git index
resource: agentmemory://observation/obs_mupxrwas_c1b0342c6137
tags: ["patch hunk extraction", "git apply --cached", "selective stage hunk", "file_write"]
timestamp: 2026-10-01T19:37:43.488141+00:00
source: agentmemory
session_id: 20261001_141756_f51cea
importance: 5
confidence: 1
---
# Summary

A Python helper script was written to isolate only the vector-flag hunk from cli.py's full diff and stage it. It extracts patch lines 190-208 from /tmp/cli-full.patch, rebases the hunk header onto HEAD at line 387, writes /tmp/cli-vector.patch, and applies it to the index with git apply --cached --recount.

## Facts
- Wrote Python script to /tmp/hermes-split-cli.py (resolved: /private/tmp/hermes-split-cli.py), 906 bytes
- Script reads /tmp/cli-full.patch and extracts hunk at patch lines 190-208 (indices 189-207)
- Rebases hunk header onto HEAD: "@@ -387,6 +387,18 @@"
- Writes filtered patch to /tmp/cli-vector.patch
- Stages hunk via `git apply --cached --recount /tmp/cli-vector.patch`
- Verification passed: lint ok, verified true

## Concepts
- patch hunk extraction
- git apply --cached
- selective stage hunk

## Files
- `/tmp/hermes-split-cli.py`

_Importance: 5 · Confidence: 1_
