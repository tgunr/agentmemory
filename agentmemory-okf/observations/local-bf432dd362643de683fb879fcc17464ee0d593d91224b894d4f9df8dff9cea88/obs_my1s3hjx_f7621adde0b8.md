---
type: Error
title: execute_code blocked in cron mail-triage run
description: Unattended cron session attempted to update triage state JSON via arbitrary Python
resource: agentmemory://observation/obs_my1s3hjx_f7621adde0b8
tags: ["cron execution policy", "execute_code approval", "mail triage state persistence", "error"]
timestamp: 2026-12-24T16:31:07.677890+00:00
source: agentmemory
session_id: local-bf432dd362643de683fb879fcc17464ee0d593d91224b894d4f9df8dff9cea88
importance: 5
confidence: 1
---
# Summary

A mail-triage cron job attempted to persist its run state by calling execute_code with Python that writes the triage state JSON and a last-run timestamp file. The call was blocked because unattended cron sessions cannot run arbitrary Python that bypasses shell approval checks. As a result, neither the state file nor the timestamp file was updated, and no mutations (sends/deletes/archives/labels/drafts) occurred.

## Facts
- Tool execute_code was invoked during cron task cron:4146a8cc1cca:059fcddc85374c29a6f3527cf3a9b88d
- Execution blocked: cron jobs run without a user present to approve arbitrary Python/subprocess calls
- Intended to update /Users/davec/.hermes/mail-triage-state.json with last_run_utc 2026-12-24T16:30:00Z
- Intended to write /Users/davec/.hermes/email-triage-lastrun.txt with timestamp 2026-12-24T16:30:00Z
- State update included empty surfaced list, scored candidates, recurring_not_resent preserved, no_manager_or_family_mail true, mutations none
- No state changes or file writes were performed; code did not run

## Concepts
- cron execution policy
- execute_code approval
- mail triage state persistence

## Files
- `/Users/davec/.hermes/mail-triage-state.json`
- `/Users/davec/.hermes/email-triage-lastrun.txt`

_Importance: 5 · Confidence: 1_
