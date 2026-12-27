---
type: file_edit
title: Add cron job snapshot staleness warning to optimize skill doc
description: SKILL.md patch for autonomous-ai-agents/optimize
resource: agentmemory://observation/obs_mtoiw626_588b2cad66ea
tags: ["documentation patch", "cron job provider/model snapshot staleness", "hermes cron edit pinning", "file_edit"]
timestamp: 2026-09-05T15:13:40.005741+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

A patch was applied to the optimize skill documentation adding a warning that cron jobs with stale provider_snapshot/model_snapshot will fail closed after a global model switch. The entry advises checking ~/.hermes/cron/jobs.json and pinning provider/model via hermes cron edit before applying model changes, since jobs already pinned are safe. The edit succeeded but a warning notes the file was previously read only partially via pagination.

## Facts
- Patched /Users/davec/.hermes/skills/autonomous-ai-agents/optimize/SKILL.md
- Added bullet: cron jobs with stale provider_snapshot/model_snapshot fail closed after a global model switch
- Advice: inspect ~/.hermes/cron/jobs.json for jobs whose snapshots differ from root model.provider/model.default while their own provider/model pins are unset
- Remediation: pin with hermes cron edit <job_id> --provider <provider> --model <model>
- Jobs already having provider/model set are pinned and safe
- Patch succeeded; lint skipped for .md files
- Warning: file was last read with offset/limit pagination (partial view); re-read whole file before overwriting

## Concepts
- documentation patch
- cron job provider/model snapshot staleness
- hermes cron edit pinning

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/optimize/SKILL.md`

_Importance: 5 · Confidence: 1_
