---
type: CommandRun
title: Search gateway logs for cron errors
description: Investigating gateway.log for session control refusals
resource: agentmemory://observation/obs_mxnsk9lh_742fe9bce34b
tags: ["log analysis", "cron job error", "absolute path requirement", "gateway.session_controls", "commandrun"]
timestamp: 2026-12-14T21:35:24.053283+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

The user searched the gateway logs for specific timestamps and error keywords related to cron jobs. The search revealed that cron submissions are being refused because the 'cwd' parameter is not an absolute path to an existing directory.

## Facts
- Command executed: grep -n "15:30:3\|15:31:0" ~/.hermes/logs/gateway.log | grep -iE "cron|refus|invalid" | tail -10
- Log entry at line 32979 shows a WARNING from gateway.session_controls
- Error: cron.submit refused for profile=default: invalid_params field=cwd detail=must be an absolute path to an existing directory

## Concepts
- log analysis
- cron job error
- absolute path requirement
- gateway.session_controls

## Files
- `~/.hermes/logs/gateway.log`

_Importance: 5 · Confidence: 1_
