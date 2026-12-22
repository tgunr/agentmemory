---
type: file_edit
title: Removed tq14, tq27, tq-stop entries from Hermes config
description: post_tool_call patch on default profile config.yaml
resource: agentmemory://observation/obs_mta0etup_10c41f6251f1
tags: ["YAML config editing", "Hermes profile configuration", "exec command entries", "file_edit"]
timestamp: 2026-08-26T11:27:31.487665+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 5
confidence: 1
---
# Summary

A patch operation removed three exec command entries (tq14, tq27, tq-stop) from the Hermes default profile config.yaml, leaving only tq08. The edit was successful and passed linting, streamlining the turboquant switch script configurations in the profile.

## Facts
- File edited: /Users/davec/.hermes/profiles/default/config.yaml
- Removed exec entries: tq14 (arg 14), tq27 (arg 27), tq-stop (arg stop)
- Kept entry: tq08 (arg 8)
- Patch succeeded with lint status ok

## Concepts
- YAML config editing
- Hermes profile configuration
- exec command entries

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 5 · Confidence: 1_
