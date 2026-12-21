---
type: CommandRun
title: DXFPreview log error query returned no results
description: Ran log show for DXFPreview process errors in last 3 minutes
resource: agentmemory://observation/obs_mw6p63f4_5eb5f3ccf3f9
tags: ["log show", "process log monitoring", "ログ監視", "process error filtering", "commandrun"]
timestamp: 2026-11-07T17:48:36.685732+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 2
confidence: 1
---
# Summary

A system log query was executed to find assert, exception, or preview-related messages from the DXFPreview process over the last 3 minutes. The command completed successfully but returned no matching log entries, indicating no such errors were logged in that window.

## Facts
- Command: log show --last 3m --style compact --predicate 'process == "DXFPreview"' 2>/dev/null | grep -iE 'assert|exception|preview' | tail -20
- Exit code: 0
- Output: empty string
- Error: null

## Concepts
- log show
- process log monitoring
- ログ監視
- process error filtering

## Files
- `/var/log/system.log`

_Importance: 2 · Confidence: 1_
