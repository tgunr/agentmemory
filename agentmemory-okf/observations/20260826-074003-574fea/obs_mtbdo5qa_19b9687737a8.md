---
type: CommandRun
title: Failed autonomous patch to turboquant-model-switch skill
description: skill_manage patch rejected: skill is user-owned, not curator-managed
resource: agentmemory://observation/obs_mtbdo5qa_19b9687737a8
tags: ["skill curation", "launchctl double-spawn", "tq_switch.sh", "turboquant MLX serving", "hermes curator adopt", "commandrun"]
timestamp: 2026-08-27T10:26:27.966444+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 5
confidence: 1
---
# Summary

An autonomous curator attempted to patch the turboquant-model-switch skill's documentation with details about a launchctl double-spawn bug over SSH, where `|| nohup …` fallback starts a second serve that crashes with Address already in use. The patch was rejected because the skill is user-owned (created_by=None) and not curator-managed. The operator must explicitly adopt the skill via `hermes curator adopt turboquant-model-switch` before autonomous patches can proceed.

## Facts
- Tool skill_manage attempted a patch action on skill 'turboquant-model-switch'
- Patch targeted troubleshooting documentation about tq_switch.sh double-spawn over SSH
- Operation failed: error states skill is not curator-managed (created_by=None)
- User-owned skills are off-limits to autonomous curation
- Suggested remediation: run `hermes curator adopt turboquant-model-switch` to opt the skill in
- Patch content described launchctl load I/O errors over SSH spawning a second serve on :8000
- Reference document: turboquant-mlx-serving's references/tq_switch-double-spawn.md

## Concepts
- skill curation
- launchctl double-spawn
- tq_switch.sh
- turboquant MLX serving
- hermes curator adopt

## Files
- `turboquant-model-switch`
- `turboquant-mlx-serving/references/tq_switch-double-spawn.md`

_Importance: 5 · Confidence: 1_
