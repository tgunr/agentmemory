---
type: CommandRun
title: Hermes config and skill shim diagnostic check
description: Verified quick_commands mappings, skill shim names, and gateway backend process
resource: agentmemory://observation/obs_mtlmhx4c_9aea8440bd57
tags: ["Hermes quick_commands", "skill shims", "config.yaml", "gateway backend", "commandrun"]
timestamp: 2026-09-03T14:31:15.177001+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 3
confidence: 1
---
# Summary

A terminal command inspected /Users/davec/.hermes/config.yaml to verify all four quick_commands entries, confirmed both apply and apply-show skill shim SKILL.md files exist, and checked for a running gateway backend. The apply and apply-show commands both delegate to optimize.py with different flags, while classify delegates to classify.py. No gateway backend process was detected.

## Facts
- apply maps to exec: python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py --apply-last
- apply-show maps to exec: python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py --last
- optimize maps to exec: python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py "$1"
- classify maps to exec: python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py "$1"
- apply/SKILL.md header shows name: apply with description about applying last optimize suggestion
- apply-show/SKILL.md head -3 did not display a name field (second line blank)
- No process matching 'serve --profile default' was found; gateway backend appears absent/stale

## Concepts
- Hermes quick_commands
- skill shims
- config.yaml
- gateway backend

## Files
- `/Users/davec/.hermes/config.yaml`
- `~/.hermes/skills/autonomous-ai-agents/apply/SKILL.md`
- `~/.hermes/skills/autonomous-ai-agents/apply-show/SKILL.md`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`

_Importance: 3 · Confidence: 1_
