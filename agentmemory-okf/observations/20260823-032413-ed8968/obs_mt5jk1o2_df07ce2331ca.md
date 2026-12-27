---
type: discovery
title: hermes-cron skill: repair jobs broken by inference-config drift
description: Loaded skill for diagnosing/repairing Hermes scheduled jobs
resource: agentmemory://observation/obs_mt5jk1o2_df07ce2331ca
tags: ["Hermes cron", "inference config drift", "spend guardrail", "provider_snapshot", "model_snapshot", "job pinning", "discovery"]
timestamp: 2026-08-23T08:24:36.687030+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 6
confidence: 1
---
# Summary

Loaded the hermes-cron skill, which documents that the most common Hermes cron "error" status is actually a scheduler spend-guardrail refusing to run unpinned jobs after global inference config drift. The correct repair is to edit jobs.json snapshots directly (not via cronjob update), pinning them to the current global provider/model, then validate JSON and re-run.

## Facts
- Skill name: hermes-cron; purpose: fix Hermes cron jobs broken by inference-config drift
- Jobs persisted in ~/.hermes/cron/jobs.json; per-run output in ~/.hermes/cron/output/<job_id>/<timestamp>.md
- Common silent failure: job reports last_status "error" but underlying service is fine; root cause is scheduler spend-guardrail
- Guardrail fires when job's stored provider_snapshot/model_snapshot differ from current global inference config and job is unpinned; RuntimeError: "Skipped to prevent unintended spend: global inference config drifted"
- Example drift: provider 'kilocode' -> 'nous'; model 'kilo-auto/efficient' -> 'tencent/hy3:free'
- cronjob action=update does NOT persist provider/model into snapshot fields (replies "No updates provided." or null); do not loop on it
- Fix: back up jobs.json, patch provider_snapshot/model_snapshot to current global config (confirm via hermes config get model/provider), validate JSON, re-run to verify last_status "ok"/execution_success true
- Alternative: pin snapshots back to original values so snapshot == current global
- Diagnostic path: cronjob action=list; read latest output file ## Error section; separate scheduler errors from task errors
- Reference: references/jobs-json-pin-fields.md for exact field shape and worked edit

## Concepts
- Hermes cron
- inference config drift
- spend guardrail
- provider_snapshot
- model_snapshot
- job pinning

## Files
- `~/.hermes/cron/jobs.json`
- `~/.hermes/cron/output/<job_id>/<timestamp>.md`
- `references/jobs-json-pin-fields.md`

_Importance: 6 · Confidence: 1_
