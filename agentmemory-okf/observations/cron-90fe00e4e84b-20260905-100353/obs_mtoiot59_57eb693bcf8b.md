---
type: Search
title: Locate "Script not found" error source
description: grep across cron and hermes_cli directories
resource: agentmemory://observation/obs_mtoiot59_57eb693bcf8b
tags: ["error message origin", "scheduler script resolution", "search"]
timestamp: 2026-09-05T15:07:56.642810+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 3
confidence: 1
---
# Summary

A grep for "Script not found" located the originating error message in scheduler_script.py at line 290, where it returns None along with a formatted "Script not found: {path}" string. No other source-level matches exist outside the cron directory.

## Facts
- Match found in /Users/davec/.hermes/hermes-agent/cron/scheduler_script.py at line 290
- Line reads: return None, f"Script not found: {path}"
- Only source match; other hits were .pyc bytecode caches

## Concepts
- error message origin
- scheduler script resolution

## Files
- `/Users/davec/.hermes/hermes-agent/cron/scheduler_script.py`

_Importance: 3 · Confidence: 1_
