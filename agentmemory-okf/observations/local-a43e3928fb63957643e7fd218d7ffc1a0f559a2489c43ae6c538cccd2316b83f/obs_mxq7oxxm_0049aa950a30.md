---
type: Error
title: execute_code blocked in cron job
description: Security restriction on arbitrary Python execution during unattended cron sessions
resource: agentmemory://observation/obs_mxq7oxxm_0049aa950a30
tags: ["unattended execution security", "cron job restrictions", "state management", "email triage", "error"]
timestamp: 2026-12-16T14:14:28.810742+00:00
source: agentmemory
session_id: local-a43e3928fb63957643e7fd218d7ffc1a0f559a2489c43ae6c538cccd2316b83f
importance: 7
confidence: 1
---
# Summary

An attempt to update the email triage state file via execute_code failed. The system blocked the action because cron jobs running in unattended mode are restricted from executing arbitrary Python code to prevent unauthorized subprocess calls.

## Facts
- The tool call tried to update a state JSON file at /Users/davec/.hermes/cron/email-inbox-triage.state.json
- Execution was blocked because execute_code allows arbitrary local Python which poses a security risk in unattended cron modes
- The attempted operation was updating email triage metadata including highest IDs seen and scan notes

## Concepts
- unattended execution security
- cron job restrictions
- state management
- email triage

## Files
- `/Users/davec/.hermes/cron/email-inbox-triage.state.json`

_Importance: 7 · Confidence: 1_
