---
type: file_edit
title: Patch hermes-cron SKILL.md with cron edit CLI guidance
description: skill_manage patch action on skill hermes-cron
resource: agentmemory://observation/obs_mtbn5cn5_eef62ffa0ab2
tags: ["hermes cron edit", "drift guardrail", "cron job pinning", "SKILL.md patch", "file_edit"]
timestamp: 2026-08-27T14:51:46.623927+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

A documentation patch was applied to the hermes-cron skill's SKILL.md, expanding a brief drift-guardrail warning into a full remediation procedure. The new content directs operators to pin provider and model on affected cron jobs via the `hermes cron edit` CLI rather than the `cronjob update` tool, use current global config values so the snapshot matches config, and disregard lingering stale drift errors in `cron list` output since the pin only affects the next run.

## Facts
- Patched SKILL.md in skill 'hermes-cron' with 1 replacement
- Recommended pin path is CLI `hermes cron edit <job_id> --provider <provider> --model <model>`, not the `cronjob update` tool
- `hermes cron edit` persists the snapshot correctly and returns the job with updated fields (exit 0)
- Drift guardrail fires for ALL jobs created before the config change; pin every affected job
- Stale-history caveat: `cron list` still prints old drift error in `Last run:` after pinning; it is a past-run record, not current state

## Concepts
- hermes cron edit
- drift guardrail
- cron job pinning
- SKILL.md patch

## Files
- `SKILL.md`

_Importance: 5 · Confidence: 1_
