---
type: Error
title: execute_code blocked in unattended cron session
description: Cron task attempted to update email triage state via Python but was denied by approval policy
resource: agentmemory://observation/obs_mxzhl5vy_7ee7f68896ca
tags: ["cron job", "execute_code", "email triage state persistence", "approval policy", "error"]
timestamp: 2026-12-23T02:01:24.238532+00:00
source: agentmemory
session_id: local-91b725d1e7de1092d9941cde3dea7db9f3d107319fefa5a0c379ea4d0de537ae
importance: 5
confidence: 1
---
# Summary

A cron task attempted to update the email-inbox-triage state JSON file using execute_code, but the call was blocked because unattended cron sessions cannot approve arbitrary Python execution. The code would have recorded results from scanning both email accounts via himalaya v2.1.0, including a Smithery security notice flagged for key rotation. The state update did not run.

## Facts
- Tool: execute_code, duration_ms: 84, status: error, is_error: true
- Task ID: cron:4146a8cc1cca:afed89e2a10b4ed3827322d3e97ced9f
- Blocked reason: execute_code runs arbitrary local Python including subprocess calls bypassing shell-string approval checks; cron jobs run without user present to approve
- Target file: ~/.hermes/cron/email-inbox-triage.state.json
- Code intended to update last_run_utc to 2026-12-23T02:00:00Z and last_run_local to 2026-12-22T20:00:00-06:00
- Accounts checked: default (davec@mac.com), gmail (davec@carltonc.com)
- Highest IDs seen: default 370013, gmail 114931; messages scanned: 16; qualified: 1
- Single qualifier was Smithery security notice about exposed API keys/account details, flagged for key rotation
- Run was via himalaya v2.1.0, read-only, no mutations
- Suggested remediation: use normal tools or set approvals.cron_mode: approve if cron profile is intentionally trusted

## Concepts
- cron job
- execute_code
- email triage state persistence
- approval policy

## Files
- `~/.hermes/cron/email-inbox-triage.state.json`

_Importance: 5 · Confidence: 1_
