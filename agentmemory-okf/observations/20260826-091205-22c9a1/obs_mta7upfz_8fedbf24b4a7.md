---
type: Observation
title: Created TurboQuant model-switch skill for Hermes
description: Skill created under mlops category with advisory lint warnings
resource: agentmemory://observation/obs_mta7upfz_8fedbf24b4a7
tags: ["TurboQuant MLX local model serving", "Hermes agent gateway configuration", "launchctl domain over SSH", "ruamel.yaml surgical editing", "skill management lint conventions", "observation"]
timestamp: 2026-08-26T14:55:49.581018+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 7
confidence: 1
---
# Summary

Created a reusable mlops skill documenting how to switch Hermes between local TurboQuant models on port 8000 and the cloud default, including the global config and launchctl quirks that make the workflow work. The creation succeeded, but lint flagged missing metadata and a missing When to Use section as advisory authoring gaps.

## Facts
- skill_manage action=create succeeded for skill turboquant-model-switch in category mlops, reporting success true.
- Skill file written to /Users/davec/.hermes/skills/mlops/turboquant-model-switch/SKILL.md.
- Skill documents switching Hermes between local TurboQuant models served on 127.0.0.1:8000 and the cloud model kilocode/tencent/hy3:free using tq_switch.sh and model_edit.py in /Users/davec/MCP_Local/turboquant-mlx-work/.
- Critical quirk: the live gateway ai.hermes.gateway resolves model/provider from the global ~/.hermes/config.yaml model block, not profiles/<name>/config.yaml.
- Gateway bounce must use launchctl kickstart -k "user/$(id -u)/ai.hermes.gateway"; the gui/<uid>/ form silently fails over SSH.
- tq_switch.sh 14, 27, or 8 selects a local model; tq_switch.sh stop restores the cloud model and bounces the gateway.
- model_edit.py takes config_path, default, provider, base_url, and context_length and performs a surgical line-based edit of the top-level model block, leaving other file content byte-identical and being idempotent.
- Line-based editing avoids ruamel.yaml full re-dump reformatting and the 'str' object does not support item assignment error from loading a config path as a bare string.
- Cron jobs created on the cloud model can hit Hermes spend-guard config drift and skip until re-pinned with hermes cron edit for the job id using --provider turboquant and --model.
- Lint warnings are advisory only: missing version, author, license, metadata.hermes.tags/related_skills, and no ## When to Use section.

## Concepts
- TurboQuant MLX local model serving
- Hermes agent gateway configuration
- launchctl domain over SSH
- ruamel.yaml surgical editing
- skill management lint conventions

## Files
- `/Users/davec/.hermes/skills/mlops/turboquant-model-switch/SKILL.md`
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/MCP_Local/turboquant-mlx-work/model_edit.py`

_Importance: 7 · Confidence: 1_
