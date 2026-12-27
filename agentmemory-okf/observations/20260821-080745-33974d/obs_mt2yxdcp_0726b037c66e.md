---
type: Search
title: Scanned Hermes skills for gating slash commands
description: Identified skills referencing /classify, /route, /optimize
resource: agentmemory://observation/obs_mt2yxdcp_0726b037c66e
tags: ["slash commands", "skill gating", "Hermes skills scanner", "command registration", "search"]
timestamp: 2026-08-21T13:11:34.099687+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 4
confidence: 1
---
# Summary

A scan of the Hermes skills directory identified five skills that reference gating slash commands. The classify skill explicitly defines a combined /optimize command, and model-selection-routing is a related routing skill. The hermes mcp test command cannot enumerate commands without a specific name argument.

## Facts
- hermes mcp test requires a name argument and cannot list all commands without it
- Five skills contain references to /classify, /route, or /optimize: reverse-proxy-debug, service-debugging, skill-library-maintenance, classify, model-selection-routing
- classify skill located at ~/.hermes/skills/autonomous-ai-agents/classify/SKILL.md mentions a combined command /optimize
- model-selection-routing skill located at ~/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md was also flagged

## Concepts
- slash commands
- skill gating
- Hermes skills scanner
- command registration

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/SKILL.md`
- `~/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`
- `~/.hermes/skills/devops/reverse-proxy-debug/SKILL.md`
- `~/.hermes/skills/software-development/service-debugging/SKILL.md`
- `~/.hermes/skills/rare/skill-library-maintenance/SKILL.md`

_Importance: 4 · Confidence: 1_
