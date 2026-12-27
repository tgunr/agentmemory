---
type: Error
title: Terminal command rejected for using foreground backgrounding
description: Attempt to inspect launchd job KiloUsageBar and test its script failed before execution
resource: agentmemory://observation/obs_munyjjm0_cee4c329f827
tags: ["launchd service inspection", "macOS GUI session", "background job execution restriction", "script testing", "error"]
timestamp: 2026-09-30T10:23:41.061980+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 2
confidence: 1
---
# Summary

A diagnostic terminal command tried to verify a macOS launchd service and directly execute the KiloUsageBar script. It failed immediately because the command used foreground backgrounding, so none of the intended checks ran. The result is an error indicating the command must be reissued with explicit background settings.

## Facts
- The command queried the macOS launchd job com.davec.kilousagebar for the current GUI user UID and inspected ~/.hermes/scripts/KiloUsageBar.
- It also attempted to run the script directly in the background with an ampersand, which the terminal rejected with exit_code -1.
- The error instructed re-sending the command without the ampersand, using background=true and notify_on_complete=true for bounded jobs, then running health checks in follow-up calls.
- The command output was empty, so no launchd, file, or process-test results were returned.

## Concepts
- launchd service inspection
- macOS GUI session
- background job execution restriction
- script testing

## Files
- `~/.hermes/scripts/KiloUsageBar`

_Importance: 2 · Confidence: 1_
