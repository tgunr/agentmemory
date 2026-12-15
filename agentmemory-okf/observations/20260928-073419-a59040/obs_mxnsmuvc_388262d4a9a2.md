---
type: CommandRun
title: Edit and run hermes cron job
description: Updating 'Important-mail monitor' via hermes CLI
resource: agentmemory://observation/obs_mxnsmuvc_388262d4a9a2
tags: ["cron job", "GatewayRPCError", "sys.modules mismatch", "hermes gateway restart", "commandrun"]
timestamp: 2026-12-14T21:37:24.936387+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

The user updated the 'Important-mail monitor' cron job and attempted a manual run. While the update succeeded, the execution encountered a GatewayRPCError and the system reported a potential module mismatch due to un-restarted gateways.

## Facts
- Cron job 4146a8cc1cca ('Important-mail monitor') was updated with schedule */30 * * * *
- Job uses 'email-inbox-triage' skill in /Users/davec
- Recent job execution failed with GatewayRPCError: invalid_params
- System warning: hermes update pulled new code but gateways were not restarted, causing potential mixed sys.modules

## Concepts
- cron job
- GatewayRPCError
- sys.modules mismatch
- hermes gateway restart

## Files
- `/Users/davec`

_Importance: 5 · Confidence: 1_
