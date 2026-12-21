---
type: Error
title: Skill patch blocked: SKILL.md not loaded in review turn
description: Attempted to patch skill 'turboquant-mlx-serving' with a bullet about /tqNN slash commands and quick_commands registration; rejected pending a skill_view read.
resource: agentmemory://observation/obs_mt9zjb1c_d1585e2aebd7
tags: ["skill patch workflow / read-before-write requirement", "turboquant MLX inference serving", "Qwen3 reasoning models and empty content mid-generation", "max_tokens / finish_reason length vs stop", "quick_commands registration and config.yaml profile", "hermes session reset and tq_switch.sh script", "error"]
timestamp: 2026-08-26T11:03:00.766515+00:00
source: agentmemory
session_id: 20260824_214219_a48204
importance: 4
confidence: 1
---
# Summary

A background curator tried to patch the turboquant-mlx-serving skill with operational notes about reasoning-model empty content and /tqNN slash-command registration. The write was rejected because SKILL.md had not been loaded in the current review turn, so the patch cannot proceed until the skill is read first. This blocks the intended documentation update and any related gateway quick_commands fixes.

## Facts
- skill_manage action=patch on skill 'turboquant-mlx-serving' was refused with error: "Refusing background curator patch for skill 'turboquant-mlx-serving': the current SKILL.md content has not been loaded in this review turn."
- Retry requires calling skill_view(name) for SKILL.md (or skill_view(name, file_path=...) for a supporting file) and then re-patching with the just-returned content; flag _read_before_write_required is true.
- The pending patch text adds a bullet stating Qwen3-series reasoning models emit empty `content` mid-thinking; short max_tokens yields `content: null`/`''` with finish_reason: length, and bumping max_tokens lets thinking finish so finish_reason: stop with non-empty content confirms success.
- The pending patch also adds a bullet stating '/tqNN isn't in the command palette' means the command is not registered: no hidden built-in /tqNN exists, and visibility requires a quick_commands entry (bare key, type: exec, command: bash tq_switch.sh NN) in the ACTIVE profile's config.yaml and/or global ~/.hermes/config.yaml; /reset maps to hermes session reset the same way.
- Patch instructions say to FIRST grep quick_commands for bare keys; if absent, add them and restart the gateway; visibility depends entirely on registration, nothing else.

## Concepts
- skill patch workflow / read-before-write requirement
- turboquant MLX inference serving
- Qwen3 reasoning models and empty content mid-generation
- max_tokens / finish_reason length vs stop
- quick_commands registration and config.yaml profile
- hermes session reset and tq_switch.sh script

## Files
- `~/.hermes/config.yaml`
- `turboquant-mlx-serving/SKILL.md`

_Importance: 4 · Confidence: 1_
