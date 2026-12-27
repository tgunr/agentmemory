---
type: CommandRun
title: Git history and uncommitted diff for Hermes config.yaml
description: Ran in ~/.hermes; inspected config.yaml changes and recent commits
resource: agentmemory://observation/obs_mt4ih34u_9e6b531e8e41
tags: ["Git diff", "YAML configuration", "config versioning", "commandrun"]
timestamp: 2026-08-22T15:06:32.859658+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

Inspected the git log and working-tree diff for ~/.hermes/config.yaml. The repository has several recent config-related commits, and the working tree contains unstaged changes including a default model switch, terminal backend change to local, increased delegation limits, and a config version bump to 38.

## Facts
- Latest commit on config.yaml: d28f341 refactor(config): reformat yaml indentation and update fallback models
- Uncommitted diff changes model.default from upstage/solar-pro4:free to tencent/hy3:free
- Uncommitted diff changes terminal.backend from ssh to local
- Uncommitted diff changes delegation.max_iterations from 50 to 250 and max_concurrent_children from 3 to 10
- Uncommitted diff bumps _config_version from 33 to 38
- stt.provider: openai was moved from stt top-level into stt.local block
- memory.nudge_interval: 10 line was removed and re-added (positional change)

## Concepts
- Git diff
- YAML configuration
- config versioning

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
