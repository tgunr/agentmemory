---
type: CommandRun
title: List non-grok__ files in grok-archive directory
description: Terminal find command explored ~/data/grok-archive excluding grok__* files
resource: agentmemory://observation/obs_mtj67qil_a1477b7d7365
tags: ["file listing", "directory exploration", "find pattern exclusion", "commandrun"]
timestamp: 2026-09-01T21:19:53.850725+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 2
confidence: 1
---
# Summary

A terminal find command listed files in ~/data/grok-archive excluding names matching grok__*, showing README.md and UUID-named image assets, then counted 91 total matching files. This was a directory exploration to understand the archive's contents.

## Facts
- Command: find ~/data/grok-archive -type f ! -name "grok__*" | head; echo "---count---"; find ~/data/grok-archive -type f ! -name "grok__*" | wc -l
- Exit code: 0, no errors
- First 10 files include README.md and 9 image assets (jpg/png) under /Users/davec/data/grok-archive/assets/
- Total count of non-grok__* files is 91

## Concepts
- file listing
- directory exploration
- find pattern exclusion

## Files
- `/Users/davec/data/grok-archive/README.md`
- `/Users/davec/data/grok-archive/assets`

_Importance: 2 · Confidence: 1_
