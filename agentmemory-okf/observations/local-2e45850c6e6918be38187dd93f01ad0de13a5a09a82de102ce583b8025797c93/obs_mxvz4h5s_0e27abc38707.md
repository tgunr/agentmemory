---
type: Error
title: write_file blocked by stale-write protection on mail-triage-state.json
description: File exists but task has not read its full current content
resource: agentmemory://observation/obs_mxvz4h5s_0e27abc38707
tags: ["stale write protection", "write_file safety", "mail triage state", "error"]
timestamp: 2026-12-20T15:01:14.080341+00:00
source: agentmemory
session_id: local-2e45850c6e6918be38187dd93f01ad0de13a5a09a82de102ce583b8025797c93
importance: 5
confidence: 1
---
# Summary

A write_file attempt to update mail-triage-state.json was rejected by the system's stale-write safety mechanism because the task had not read the file's complete current content. No changes were written to disk. The task must reload the full file, merge the intended change, and retry write_file, or prefer patch for small targeted edits to preserve unrelated content.

## Facts
- Tool: write_file, duration 156 ms, status: error
- Path: /Users/davec/.hermes/mail-triage-state.json, stale_write_blocked: true
- File was NOT modified; overwrite refused to prevent clobbering concurrent changes
- Task ID: cron:4146a8cc1cca:9160e4edf5834e80b9193134a469bf9c; tool_call_id: call_0955ec035f377af7187754e0
- Required remediation: read full file, merge changes, then write again; or use patch for targeted edits

## Concepts
- stale write protection
- write_file safety
- mail triage state

## Files
- `/Users/davec/.hermes/mail-triage-state.json`

_Importance: 5 · Confidence: 1_
