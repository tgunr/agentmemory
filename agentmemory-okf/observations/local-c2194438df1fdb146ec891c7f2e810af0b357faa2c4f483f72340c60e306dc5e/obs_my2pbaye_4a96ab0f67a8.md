---
type: CommandRun
title: execute_code blocked in unattended cron session
description: Post-tool-call hook showing arbitrary Python execution rejected by security policy
resource: agentmemory://observation/obs_my2pbaye_4a96ab0f67a8
tags: ["execute_code restriction", "cron unattended execution", "mail triage state", "Hermes agent", "commandrun"]
timestamp: 2026-12-25T08:00:59.702639+00:00
source: agentmemory
session_id: local-c2194438df1fdb146ec891c7f2e810af0b357faa2c4f483f72340c60e306dc5e
importance: 5
confidence: 1
---
# Summary

A scheduled cron task attempted to run arbitrary Python via execute_code to persist mail triage state for two email accounts, but the platform blocked it because unattended cron sessions cannot execute unapproved local Python. The code did not run, so no state files were modified. This highlights the security boundary between interactive tool use and scheduled automated execution.

## Facts
- Tool execute_code was called with Python code to update ~/.hermes/mail-triage-state.json and ~/.hermes/email-triage-lastrun.txt
- Execution was BLOCKED: status error, is_error true, duration_ms 166
- Reason: cron jobs run unattended without user approval; arbitrary local Python including subprocess calls bypasses shell-string approval checks
- Task ID: cron:4146a8cc1cca:d6f482df14584e0b82c8064fd45df3f5; turn ID local-c2194438df1fdb146ec891c7f2e810af0b357faa2c4f483f72340c60e306dc5e
- Intended code would record last_run_utc 2026-12-25T08:00:00Z, track iCloud (davec@mac.com) and Gmail (davec@carltontc.com) INBOX triage state, newest IDs 370208 and 115030, and mark result as [SILENT]
- No mutations occurred (no send/delete/archive/label/drafts written)

## Concepts
- execute_code restriction
- cron unattended execution
- mail triage state
- Hermes agent

## Files
- `~/.hermes/mail-triage-state.json`
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 5 · Confidence: 1_
