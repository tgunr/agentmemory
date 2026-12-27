---
type: Error
title: write_file blocked: stale content overwrite refused
description: post_tool_call hook output for email-triage-state.json
resource: agentmemory://observation/obs_my3ar2oe_99e8beca759b
tags: ["stale write prevention", "read-before-write safety", "file overwrite protection", "error"]
timestamp: 2026-12-25T18:01:07.406658+00:00
source: agentmemory
session_id: local-e9d6b8a01e4d6a3018612254225a92bb863fba45fd8f726035a524236eb0aad9
importance: 5
confidence: 1
---
# Summary

A write_file call was rejected because the target file already exists on disk but the current task context has not read its full contents. The system refuses to allow a stale conversation copy to overwrite current disk state. The agent must read every page of the file, merge changes, and retry write_file, or use patch for targeted small edits instead.

## Facts
- Tool: write_file on /Users/davec/.hermes/cron/email-triage-state.json
- Status: error, stale_write_blocked=true, file NOT modified
- Reason: task has not seen full current content of the file; read before write required
- Attempted content included last_run 2026-12-25T12:00:00-06:00, 50 new mails, 0 matches, iCloud and Gmail account stats
- Task ID: cron:4146a8cc1cca:a2e2bc3a22d341f997a4a0c232fc8184
- Tool call ID: call_83618bd2afb4f04a2bbffddd

## Concepts
- stale write prevention
- read-before-write safety
- file overwrite protection

## Files
- `/Users/davec/.hermes/cron/email-triage-state.json`

_Importance: 5 · Confidence: 1_
