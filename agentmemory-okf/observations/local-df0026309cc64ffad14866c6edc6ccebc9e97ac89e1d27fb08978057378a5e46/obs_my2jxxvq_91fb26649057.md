---
type: CommandRun
title: Cron execute_code blocked by security policy
description: Unattended cron job attempted to write email triage state via Python
resource: agentmemory://observation/obs_my2jxxvq_91fb26649057
tags: ["cron job", "execute_code security block", "email inbox triage state", "unattended execution approval", "commandrun"]
timestamp: 2026-12-25T05:30:38.150014+00:00
source: agentmemory
session_id: local-df0026309cc64ffad14866c6edc6ccebc9e97ac89e1d27fb08978057378a5e46
importance: 5
confidence: 1
---
# Summary

A cron job attempted to execute Python code to persist email inbox triage state to ~/.hermes/cron/email-inbox-triage.state.json, but the execute_code tool was blocked by security policy because cron jobs run unattended without a user present to approve arbitrary local Python execution. The code would have recorded accounts checked, message ID high-water marks, and a triage summary, but no changes were made.

## Facts
- Tool execute_code was blocked: arbitrary local Python not allowed in unattended cron sessions
- Task ID: cron:4146a8cc1cca:a411ab07815c47f08d20687f921c629f; tool_call_id: call_ee1884788b8f2926db58ef5c
- Target state file: ~/.hermes/cron/email-inbox-triage.state.json
- Intended to log email triage run with account high-water marks, message counts, and triage notes
- Error suggests using normal tools or setting approvals.cron_mode: approve for trusted cron profiles
- Code did not run; duration_seconds 0, tool_calls_made 0

## Concepts
- cron job
- execute_code security block
- email inbox triage state
- unattended execution approval

## Files
- `~/.hermes/cron/email-inbox-triage.state.json`

_Importance: 5 · Confidence: 1_
