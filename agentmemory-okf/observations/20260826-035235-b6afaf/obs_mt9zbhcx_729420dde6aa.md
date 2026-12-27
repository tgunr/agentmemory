---
type: file_edit
title: Replaced pitfalls in turboquant-mlx-serving SKILL.md
description: Hermes quick_command leading-slash and profile coverage notes
resource: agentmemory://observation/obs_mt9zbhcx_729420dde6aa
tags: ["Hermes quick_command leading slash", "Hermes profile configuration", "documentation patch", "file_edit"]
timestamp: 2026-08-26T10:56:55.710436+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

A patch replaced an outdated caching pitfall in the turboquant-mlx-serving skill doc with two operational pitfalls: leading-slash `quick_command` keys are invisible to Hermes dispatch, and commands must be mass-patched across all 9 profiles to be available everywhere. This matters for debugging "command doesn't exist" errors and ensuring consistent tooling across Hermes profiles.

## Facts
- Replaced the `--cache-budget-gb`/`load_streaming` pitfall with two new pitfalls about leading-slash `quick_command` keys and incomplete profile coverage
- Hermes dispatch strips the leading slash (`cmd[1:]`) before lookup, so `/tq08:` keys never match `/tq08` invocations
- Hermes has 9 profiles on this machine; `tqNN` added only to default/develop/ollama won't appear on ai/cc/personal/ranch/shop/systems
- File modified: /Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md
- Lint skipped: no linter for .md files

## Concepts
- Hermes quick_command leading slash
- Hermes profile configuration
- documentation patch

## Files
- `/Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md`

_Importance: 5 · Confidence: 1_
