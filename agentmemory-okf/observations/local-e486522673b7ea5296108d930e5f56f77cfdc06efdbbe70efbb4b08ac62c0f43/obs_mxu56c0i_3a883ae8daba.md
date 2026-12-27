---
type: CommandRun
title: Edited Important-mail monitor cron job via Hermes
description: Ran `hermes cron edit` to update job 4146a8cc1cca schedule and instructions
resource: agentmemory://observation/obs_mxu56c0i_3a883ae8daba
tags: ["cron job scheduling", "himalaya email client", "email-inbox-triage", "host-specific execution (mini.local vs pve.local)", "commandrun"]
timestamp: 2026-12-19T08:15:06.066407+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 5
confidence: 1
---
# Summary

A terminal command edited Hermes cron job 4146a8cc1cca to run the Important-mail monitor every 30 minutes from /home/davec. The job uses himalaya to summarize Gmail Important mail needing attention, but only on mini.local where mail access exists; on pve.local it must gracefully decline if himalaya or the mail config is missing. The edit succeeded with no errors.

## Facts
- Job ID: 4146a8cc1cca, Name: Important-mail monitor
- Schedule: */30 * * * * (every 30 minutes)
- Skills: email-inbox-triage
- Workdir: /home/davec
- Prompt checks Gmail Important folder via `himalaya envelope list --account default --folder [Gmail]/Important` on mini.local only
- On pve.local himalaya and mail store are absent; if missing, state job belongs on mini.local and stop without inventing mail or installing anything
- Command completed successfully (exit_code 0, duration 5399ms)

## Concepts
- cron job scheduling
- himalaya email client
- email-inbox-triage
- host-specific execution (mini.local vs pve.local)

## Files
- `/home/davec`

_Importance: 5 · Confidence: 1_
