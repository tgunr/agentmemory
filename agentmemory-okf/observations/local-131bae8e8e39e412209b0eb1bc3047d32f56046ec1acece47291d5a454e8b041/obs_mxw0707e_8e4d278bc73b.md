---
type: Error
title: execute_code blocked for unattended cron mail state update
description: Cron task attempted to update ~/.hermes/mail-triage-state.json via Python but was denied
resource: agentmemory://observation/obs_mxw0707e_8e4d278bc73b
tags: ["unattended cron execution", "code execution sandboxing", "mail triage state persistence", "approvals.cron_mode", "error"]
timestamp: 2026-12-20T15:31:11.690805+00:00
source: agentmemory
session_id: local-131bae8e8e39e412209b0eb1bc3047d32f56046ec1acece47291d5a454e8b041
importance: 5
confidence: 1
---
# Summary

An unattended cron job attempted to run Python code via execute_code to update mail triage state in ~/.hermes/mail-triage-state.json, but the call was blocked because arbitrary local Python execution is not permitted without user approval in unattended sessions. The code would have recorded the 15:30 UTC run details, including email scope, newest message IDs, surfaced items from keyword sweeps, and mutation history.

## Facts
- Tool execute_code was blocked: arbitrary local Python execution including subprocess calls bypasses shell-string approval checks
- Cron jobs run without a user present to approve, so the code did not run
- Target state file: ~/.hermes/mail-triage-state.json
- Intended last_run_utc: 2026-12-20T15:30:00Z
- Scope: INBOX since 2026-12-20 09:00 CST; keyword sweep for deadline/urgent/action required/final notice since 2026-12-18
- newest_ids: default 369796, gmail 114805
- 09:30 run surfaced only newsletters/promos and digests; no manager/family mail, no reply requests, no deadlines
- Suggested remediation: use normal tools or set approvals.cron_mode: approve only if cron profile is intentionally trusted
- Tool call ID: call_74bea7b46e05286f351b663b; task ID: cron:4146a8cc1cca:dfcf1be0915a4cf8a1caa907d5da6cbe

## Concepts
- unattended cron execution
- code execution sandboxing
- mail triage state persistence
- approvals.cron_mode

## Files
- `~/.hermes/mail-triage-state.json`

_Importance: 5 · Confidence: 1_
