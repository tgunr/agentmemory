---
type: CommandRun
title: Hermes quick commands registered but `quick` subcommand invalid
description: Verified quick_commands config; smoke test `hermes quick apply-show` failed
resource: agentmemory://observation/obs_mtllpy2v_d5894fa6ae5b
tags: ["hermes CLI quick commands", "subcommand validation", "command registration", "commandrun"]
timestamp: 2026-09-03T14:09:30.052672+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

The configuration verification confirmed two quick commands are registered in hermes config, both invoking the optimize.py script with different flags. However, the smoke test showed that `hermes quick apply-show` fails because `quick` is not a recognized hermes subcommand, meaning the registered quick commands cannot be invoked through that CLI path.

## Facts
- `quick_commands.apply` is registered: runs `python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py --apply-last` as exec type
- `quick_commands.apply-show` is registered: runs `python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py --last` as exec type
- `hermes quick apply-show` is invalid; `quick` is not a valid hermes top-level subcommand

## Concepts
- hermes CLI quick commands
- subcommand validation
- command registration

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 5 · Confidence: 1_
