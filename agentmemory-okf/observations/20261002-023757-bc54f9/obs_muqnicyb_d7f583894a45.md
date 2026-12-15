---
type: CommandRun
title: Check git status and diff in ~/.hermes
description: Reviewing uncommitted changes in the hermes repository
resource: agentmemory://observation/obs_muqnicyb_d7f583894a45
tags: ["git status", "git submodules", "dirty subproject", "skill management", "commandrun"]
timestamp: 2026-10-02T07:38:08.527310+00:00
source: agentmemory
session_id: 20261002_023757_bc54f9
importance: 3
confidence: 1
---
# Summary

The user checked the current state of the ~/.hermes repository. There are significant pending changes across multiple skill modules and a dirty subproject status in hermes-agent.

## Facts
- Multiple files in skills/ directories are modified (M)
- New untracked files and directories exist (??) including token_audit.py and gcode-stacked-prints/
- The hermes-agent subproject has a dirty state with a new commit hash
- Modified files include config.yaml, hermes-agent, and various skill definitions

## Concepts
- git status
- git submodules
- dirty subproject
- skill management

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/hermes-agent`
- `~/.hermes/skills/autonomous-ai-agents/classify/SKILL.md`
- `~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/SKILL.md`
- `~/.hermes/skills/devops/kanban-orchestrator/SKILL.md`
- `~/.hermes/skills/devops/kanban-worker/SKILL.md`
- `~/.hermes/skills/software-development/hermes-desktop/SKILL.md`
- `~/.hermes/skills/software-development/hermes-desktop/references/profile-rail-pulse.md`
- `~/.hermes/skills/autonomous-ai-agents/hermes-config-audit/scripts/token_audit.py`

_Importance: 3 · Confidence: 1_
