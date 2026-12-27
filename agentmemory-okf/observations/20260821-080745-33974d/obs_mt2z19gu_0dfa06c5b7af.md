---
type: discovery
title: Verified /classify, /route, /optimize command discovery
description: Inspected Hermes quick_commands and skill SKILL.md files for slash command mentions
resource: agentmemory://observation/obs_mt2z19gu_0dfa06c5b7af
tags: ["Hermes quick_commands", "slash command discovery", "skill library maintenance", "model selection routing", "discovery"]
timestamp: 2026-08-21T13:14:35.690148+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 6
confidence: 1
---
# Summary

A terminal check confirmed that all three slash commands are registered as Hermes quick_commands and point to classification/routing scripts under ~/.hermes/skills/autonomous-ai-agents. It also found several skill documents that mention these commands, which matters for discoverability and avoiding duplicate or conflicting command definitions.

## Facts
- quick_commands.classify exists and runs: python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py "$1"
- quick_commands.route exists and runs: python3 ~/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py "$1"
- quick_commands.optimize exists and runs: python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py "$1"
- /route is mentioned in devops/reverse-proxy-debug/SKILL.md, software-development/service-debugging/SKILL.md, rare/skill-library-maintenance/SKILL.md, autonomous-ai-agents/classify/SKILL.md, and autonomous-ai-agents/model-selection-routing/SKILL.md
- /optimize is mentioned in rare/skill-library-maintenance/SKILL.md and autonomous-ai-agents/classify/SKILL.md
- /classify is mentioned only in autonomous-ai-agents/classify/SKILL.md

## Concepts
- Hermes quick_commands
- slash command discovery
- skill library maintenance
- model selection routing

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`
- `/Users/davec/.hermes/skills/rare/skill-library-maintenance/SKILL.md`
- `/Users/davec/.hermes/skills/devops/reverse-proxy-debug/SKILL.md`
- `/Users/davec/.hermes/skills/software-development/service-debugging/SKILL.md`

_Importance: 6 · Confidence: 1_
