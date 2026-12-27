---
type: Error
title: write_file blocked by stale-write guard
description: Attempted overwrite of /Users/davec/.hermes/cron/email-inbox-triage.state.json without full prior read
resource: agentmemory://observation/obs_mxzhl9rt_458b0a0f1956
tags: ["stale-write protection", "file overwrite guard", "cron state management", "email triage", "error"]
timestamp: 2026-12-23T02:01:29.273919+00:00
source: agentmemory
session_id: local-91b725d1e7de1092d9941cde3dea7db9f3d107319fefa5a0c379ea4d0de537ae
importance: 4
confidence: 1
---
# Summary

A write_file call to update the Hermes email-inbox-triage state JSON was rejected by a stale-write safety guard. The task attempted to overwrite the existing file without first reading its full current contents, so the disk file remained unchanged. The caller must read every page of the file, merge the intended change, and retry write_file, or use patch for a targeted edit to preserve unrelated content.

## Facts
- Tool: write_file
- Path: /Users/davec/.hermes/cron/email-inbox-triage.state.json
- Error code: stale_write_blocked
- File was NOT modified
- Task ID: cron:4146a8cc1cca:afed89e2a10b4ed3827322d3e97ced9f
- Duration: 22ms
- Attempted content was email triage state JSON (last_run_utc, accounts_checked, highest_id_seen, qualified count, note)

## Concepts
- stale-write protection
- file overwrite guard
- cron state management
- email triage

## Files
- `/Users/davec/.hermes/cron/email-inbox-triage.state.json`

_Importance: 4 · Confidence: 1_
