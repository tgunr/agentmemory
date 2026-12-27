---
type: Error
title: Skill creation failed: frontmatter missing 'name' field
description: Attempted to create an mlops skill for TurboQuant/Hermes model switching; tool rejected it.
resource: agentmemory://observation/obs_mta7tlly_528708f229f2
tags: ["Hermes gateway", "TurboQuant MLX", "launchctl", "ruamel.yaml", "skill frontmatter", "model configuration", "error"]
timestamp: 2026-08-26T14:54:57.955847+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 4
confidence: 1
---
# Summary

A skill creation attempt for documenting TurboQuant-MLX model switching in Hermes failed because the skill frontmatter lacked a required name field. The underlying workflow and its config/launchctl quirks are technically important, so they were captured as facts even though the skill was not created.

## Facts
- skill_manage action=create with category mlops failed with error: "Frontmatter must include 'name' field."
- The proposed skill documented switching Hermes between local TurboQuant-MLX models (14B/27B/8B) and cloud via /tq14, /tq27, /tq08, and /tq-stop.
- Scripts tq_switch.sh and model_edit.py live under /Users/davec/MCP_Local/turboquant-mlx-work/.
- The live gateway plist is ai.hermes.gateway and is launched without a --profile flag; it reads model/provider from the global ~/.hermes/config.yaml model block, not from profiles/<name>/config.yaml.
- Over SSH, launchctl kickstart -k must target user/$(id -u)/ai.hermes.gateway; gui/$(id -u)/ai.hermes.gateway silently fails.
- tq_switch.sh 14, 27, or 8 tears down the TurboQuant serve, writes a marker file for com.turboquant.serve on port :8000, rewrites the global model block (default/provider/base_url/context_length) while preserving other sub-keys, then bounces the gateway.
- Restoring cloud runs tq_switch.sh stop, setting model back to kilocode/tencent/hy3:free with provider kilocode and empty base_url.
- model_edit.py takes config_path default provider base_url context_length, performs a surgical line-based edit of the top-level model block, is idempotent, and leaves other file content byte-identical.
- Cron jobs created while on the cloud model can show config drift and skip until re-pinned with hermes cron edit job-id --provider turboquant --model model-id; this is Hermes spend-guard behavior.

## Concepts
- Hermes gateway
- TurboQuant MLX
- launchctl
- ruamel.yaml
- skill frontmatter
- model configuration

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/MCP_Local/turboquant-mlx-work/model_edit.py`
- `/Users/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
