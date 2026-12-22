---
type: CommandRun
title: Inspecting scan_skill_commands for classify/route/optimize commands
description: Python script querying Hermes agent skill command registry
resource: agentmemory://observation/obs_mt2zkxbs_600887de1527
tags: ["skill command scanning", "MCP router", "prompt classification", "Hermes skills", "commandrun"]
timestamp: 2026-08-21T13:29:53.077552+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 5
confidence: 1
---
# Summary

Ran a Python script importing scan_skill_commands from the Hermes agent to inspect what skill commands it returns, filtering for keys containing 'classify', 'route', or 'optimize'. Discovered three relevant skills (/classify, /mcp-router-guide, /optimize) related to prompt classification and MCP server routing, plus that /kanban was skipped due to a collision with a core Hermes command. Total skill command count is 148.

## Facts
- scan_skill_commands() returns 148 total skill commands
- /classify: Classify a prompt with on-device FM and suggest MCP servers; SUGGEST-only, applies after user accepts
- /mcp-router-guide: Use MCP Router app as master proxy for all MCP servers including native web search and fallback tools
- /optimize: Combined prompt router + MCP classifier; suggest model AND MCP servers in one pass, applies both on accept
- /kanban skipped: collides with a core Hermes command; use '/skill kanban' instead
- Skill directories under /Users/davec/.hermes/skills/autonomous-ai-agents/

## Concepts
- skill command scanning
- MCP router
- prompt classification
- Hermes skills

## Files
- `/Users/davec/.hermes/hermes-agent/agent/skill_commands.py`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/mcp-router-guide/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/optimize/SKILL.md`

_Importance: 5 · Confidence: 1_
