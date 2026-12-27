---
type: CommandRun
title: Hermes OKF mirror export failed due to missing Python script
description: Post-tool-call observation for task local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
resource: agentmemory://observation/obs_mxu6n77p_7e62ef9fe7c0
tags: ["Hermes session export", "path mismatch between macOS and Linux", "missing script file", "commandrun"]
timestamp: 2026-12-19T08:56:12.613048+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 5
confidence: 1
---
# Summary

A terminal command to mirror Hermes sessions to /home/davec/data/okf/hermes/bundle failed because the referenced Python export script at /Users/davec/.hermes/scripts/hermes_conversation_export.py is missing. The path appears to be macOS-specific while the command runs on Linux, causing the export to fail and leaving the bundle directory empty.

## Facts
- Command attempted to run ~/.hermes/scripts/hermes-okf-mirror.sh on Linux (/home/davec)
- Script invoked /Users/davec/.hermes/scripts/hermes_conversation_export.py which does not exist (Errno 2)
- Export failed with "EXPORT_FAILED: hermes_conversation_export.py exited non-zero"
- Bundle directory ~/data/okf/hermes/bundle exists but contains 0 files
- Command duration was 275ms; exit_code was 1
- Path mismatch: script references macOS /Users/davec path while executing on Linux /home/davec

## Concepts
- Hermes session export
- path mismatch between macOS and Linux
- missing script file

## Files
- `/home/davec/.hermes/scripts/hermes-okf-mirror.sh`
- `/home/davec/data/okf/hermes/bundle`

_Importance: 5 · Confidence: 1_
