---
type: FileRead
title: Read optimize skill documentation
description: Read /Users/davec/.hermes/skills/autonomous-ai-agents/optimize/SKILL.md describing combined model routing + MCP classification
resource: agentmemory://observation/obs_mt304i1y_5ad96e3efb39
tags: ["skill documentation", "model routing", "MCP server classification", "slash command /optimize", "config.yaml enabled flags", "dry-run vs apply", "fileread"]
timestamp: 2026-08-21T13:45:06.403576+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 4
confidence: 1
---
# Summary

The agent read the optimize skill documentation to understand the /optimize slash command's workflow: run a combined script that recommends a model and minimal MCP servers, then get explicit user acceptance before applying changes. The key detail is that applying is stateful and writes live config.yaml plus emits a /model command, so the accept gate matters.

## Facts
- Skill name is "optimize" v1.0.0, MIT licensed, author Hermes Agent; runs both model routing and MCP classification in one pass.
- Primary command: python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py "<prompt>" prints MODEL/PROVIDER and MCP SERVERS sections and proposed apply actions.
- Default is dry-run; --apply writes MCP enabled: flags in config.yaml via apply_classify.py and prints /model <provider/model> command for the agent to issue.
- Accept gate required: user must reply yes/no/modify before --apply; stateful write of LIVE config.yaml is gated.
- Options include --enable server1 server2 … to override MCP set and skip classifier; /classify and /route are the split single-purpose commands.
- Linked scripts: classify/scripts/optimize.py, classify/scripts/classify.py, classify/scripts/apply_classify.py, model-selection-routing/scripts/router.py.
- references/dispatch.md documents how /optimize surfaces via skill scanner + quick_commands and history of redundant-skill-removal incident.

## Concepts
- skill documentation
- model routing
- MCP server classification
- slash command /optimize
- config.yaml enabled flags
- dry-run vs apply

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/optimize/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/optimize/references/dispatch.md`

_Importance: 4 · Confidence: 1_
