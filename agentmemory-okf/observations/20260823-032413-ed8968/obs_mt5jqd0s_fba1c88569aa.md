---
type: CommandRun
title: AgentMemory OKF mirror cron job finished with export failure
description: Waited for cron job 9dfd463ca7d0; final status was ok but output showed AgentMemory export HTTP 500 failure.
resource: agentmemory://observation/obs_mt5jqd0s_fba1c88569aa
tags: ["cron job status polling", "AgentMemory export", "HTTP 500 internal server error", "launchctl service restart", "OKF mirror", "commandrun"]
timestamp: 2026-08-23T08:29:31.367905+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 4
confidence: 1
---
# Summary

The agent polled a cron job until its status changed to ok and then inspected the latest output. The job status was ok, but the underlying OKF mirror export failed because AgentMemory returned HTTP 500 at http://127.0.0.1:3111 after three attempts.

## Facts
- Background cron job 9dfd463ca7d0 changed from error to ok after about 60 seconds; final last_status= ok, last_delivery_error= None, last_run_at= 2026-08-23T03:29:24.853718-05:00.
- Latest output file /Users/davec/.hermes/cron/output/9dfd463ca7d0/2026-08-23_03-29-24.md said the intended script /Volumes/AI/Servers/agentmemory-kilo-hooks/okf_mirror.sh did not exist because agentmemory-kilo-hooks is directly under /Volumes/AI/, not under Servers/.
- The actual script /Volumes/AI/agentmemory-kilo-hooks/okf_mirror.sh was run, but export to http://127.0.0.1:3111 failed with HTTP 500 on all 3 attempts and returned EXPORT_FAILED after attempt 3/3.
- Suggested remediation was launchctl unload/load com.github.agentmemory.plist to restart the AgentMemory service, but it was not applied because the task was report-only; no changes were committed or pushed.
- The terminal command exited with code 0 despite the mirror export failure.

## Concepts
- cron job status polling
- AgentMemory export
- HTTP 500 internal server error
- launchctl service restart
- OKF mirror

## Files
- `/Users/davec/.hermes/cron/jobs.json`
- `/Users/davec/.hermes/cron/output/9dfd463ca7d0/2026-08-23_03-29-24.md`
- `/Volumes/AI/agentmemory-kilo-hooks/okf_mirror.sh`

_Importance: 4 · Confidence: 1_
