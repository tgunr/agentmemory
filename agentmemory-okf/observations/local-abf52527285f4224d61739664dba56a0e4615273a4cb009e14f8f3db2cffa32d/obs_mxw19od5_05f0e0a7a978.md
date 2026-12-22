---
type: Error
title: execute_code blocked in unattended cron session
description: Mail triage state update for ~/.hermes/mail-triage-state.json did not run
resource: agentmemory://observation/obs_mxw19od5_05f0e0a7a978
tags: ["execute_code restriction", "unattended cron execution", "mail triage state", "approvals.cron_mode", "error"]
timestamp: 2026-12-20T16:01:15.929774+00:00
source: agentmemory
session_id: local-abf52527285f4224d61739664dba56a0e4615273a4cb009e14f8f3db2cffa32d
importance: 5
confidence: 1
---
# Summary

A cron-triggered execute_code call attempted to update the mail triage state JSON at ~/.hermes/mail-triage-state.json after an email scan. The system blocked it because execute_code runs arbitrary local Python, including subprocess calls that evade shell-string approval checks, and cron jobs run without a user present to approve them. The update did not run, leaving the state file unchanged.

## Facts
- Tool execute_code was invoked from cron task cron:4146a8cc1cca:69935e74dae247e9a10d768e053ddea7
- Execution was blocked: arbitrary local Python not permitted in unattended cron sessions; bypasses shell-string approval checks
- Target file: ~/.hermes/mail-triage-state.json
- Intended updates included last_run_utc (2026-12-20T16:00:00Z), scope (INBOX keyword sweep since 2026-12-18), newest_ids, surfaced GoDaddy domain expiry, recurring items, and mutations: none
- Code did not execute: duration_seconds 0, tool_calls_made 0
- Remediation suggested: use normal tools, or set approvals.cron_mode if the cron profile is intentionally trusted

## Concepts
- execute_code restriction
- unattended cron execution
- mail triage state
- approvals.cron_mode

## Files
- `~/.hermes/mail-triage-state.json`

_Importance: 5 · Confidence: 1_
