---
type: discovery
title: Loaded hermes-cron-troubleshooting skill
description: Skill devops/hermes-cron-troubleshooting describes fixes for Hermes cron jobs that error or stop firing
resource: agentmemory://observation/obs_mt5jk1yz_547726c1fb5c
tags: ["Hermes cron jobs", "cronjob CLI (list/run/update/remove)", "provider_snapshot / model_snapshot pinning", "inference config drift guardrail", "jobs.json manual edit", "cron output markdown logs", "bluebubbles-gateway delivery errors", "discovery"]
timestamp: 2026-08-23T08:24:37.112478+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 5
confidence: 1
---
# Summary

A skill view surfaced the Hermes cron troubleshooting playbook for recurring job failures. The key insight is that the inference-config drift guardrail is bypassed by editing provider_snapshot/model_snapshot directly in jobs.json rather than using the cronjob update command, which silently drops the pin. This matters because jobs that appear "fixed" by a CLI update keep erroring otherwise.

## Facts
- Skill covers scheduler-side causes only; delivery failures after a job ran belong to the bluebubbles-gateway skill.
- Failure 1: RuntimeError "Skipped to prevent unintended spend: global inference config drifted since this job was created (provider 'kilocode' -> 'nous'; model 'kilo-auto/efficient' -> 'tencent/hy3:free'), and this job is unpinned." No inference call was made; fix requires explicit pinning via cronjob action=update.
- Trap: documented cronjob update ... provider=... model=... does NOT write the pin; the pin lives in provider_snapshot/model_snapshot fields in ~/.hermes/cron/jobs.json, and the cronjob tool silently drops those args, echoing model: null even on success.
- Fix: back up with cp -p ~/.hermes/cron/jobs.json ~/.hermes/cron/jobs.json.bak-$(date +%Y%m%d), then set provider_snapshot to "nous" and model_snapshot to "tencent/hy3:free" in the job object, save, and run cronjob run <id>; last_status becomes ok.
- Both pinned values are free-tier in this environment so pinning to the current config is safe; if moving to a paid default, pin to the original values reported by the guardrail to avoid unintended spend.
- Failure 2: last_status ok but last_delivery_error set means the script ran but the result could not be delivered; reproduce with `hermes cron run <id>` from a Terminal. bluebubbles errors include Errno 48 port collision, clean-exit restart, and flaky HTTP 000.
- Verification: cronjob run <id> then cronjob list, confirming last_status ok and last_delivery_error null; the freshest cron/output/<job_id>/<timestamp>.md is the source of truth for why a run failed, since the list shows only a final status string.
- Pitfalls: editing jobs.json while the scheduler is live is fine (it re-reads on the next tick) but always back it up first; cronjob remove <id> suffices when the underlying service (e.g. fm serve) runs persistently via launchctl, making a watchdog cron redundant.

## Concepts
- Hermes cron jobs
- cronjob CLI (list/run/update/remove)
- provider_snapshot / model_snapshot pinning
- inference config drift guardrail
- jobs.json manual edit
- cron output markdown logs
- bluebubbles-gateway delivery errors

## Files
- `devops/hermes-cron-troubleshooting/SKILL.md`
- `/Users/davec/.hermes/skills/devops/hermes-cron-troubleshooting`
- `/Users/davec/.hermes/cron/jobs.json`

_Importance: 5 · Confidence: 1_
