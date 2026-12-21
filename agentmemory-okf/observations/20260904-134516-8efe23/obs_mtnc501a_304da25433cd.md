---
type: Error
title: process_manage wait failed: session_id required
description: Waiting on process proc_0683efe580b9 rejected for missing session_id
resource: agentmemory://observation/obs_mtnc501a_304da25433cd
tags: ["process_manage", "background process wait", "session_id parameter", "tool call error", "error"]
timestamp: 2026-09-04T19:16:48.620677+00:00
source: agentmemory
session_id: 20260904_134516_8efe23
importance: 2
confidence: 1
---
# Summary

The agent attempted to wait up to 300 seconds on background process proc_0683efe580b9 via process_manage, but the call was rejected because the wait action requires a session_id parameter that was omitted. The process status remains unretrieved, so the wait must be retried with a valid session_id.

## Facts
- Called process_manage with action="wait" on process_id "proc_0683efe580b9" and timeout 300
- Tool returned error: "session_id is required for wait"
- No session_id was supplied in the input payload
- Process output/wait result was not obtained

## Concepts
- process_manage
- background process wait
- session_id parameter
- tool call error

_Importance: 2 · Confidence: 1_
