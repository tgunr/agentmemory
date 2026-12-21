---
type: CommandRun
title: Git status check: classify SKILL.md tracked, backup untracked
description: Verified repo state for /Users/davec/.hermes before/after edits
resource: agentmemory://observation/obs_mur9a7f7_0ec64b3d2394
tags: ["git status porcelain", "git ls-files --error-unmatch", "git check-ignore", "tracked vs untracked vs ignored files", "commandrun"]
timestamp: 2026-10-02T17:47:39.664279+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 3
confidence: 1
---
# Summary

A verification command confirmed the repository state of the hermes configuration and skills. The deployed classify skill file is tracked, while a .bak-prepin backup and several new skill directories/scripts exist as untracked files, meaning they are not yet committed or ignored.

## Facts
- git -C /Users/davec/.hermes status --porcelain shows modified tracked files: config.yaml and hermes-agent
- Untracked files: skills/autonomous-ai-agents/classify/SKILL.md.bak-prepin, skills/autonomous-ai-agents/hermes-config-audit/scripts/token_audit.py, skills/gcode-stacked-prints/, skills/productivity/product-research/references/app-and-oss-evaluation.md, skills/slicer-automation/
- skills/autonomous-ai-agents/classify/SKILL.md IS tracked in the git repo (git ls-files --error-unmatch succeeded, printing the path)
- skills/autonomous-ai-agents/classify/SKILL.md.bak-prepin is NOT gitignored (git check-ignore found no rule), so it is a plain untracked backup file

## Concepts
- git status porcelain
- git ls-files --error-unmatch
- git check-ignore
- tracked vs untracked vs ignored files

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/SKILL.md.bak-prepin`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/token_audit.py`

_Importance: 3 · Confidence: 1_
