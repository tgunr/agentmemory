---
type: Search
title: session_search reveals /route and /classify command mechanics
description: Query: optimize suggestion MODEL PROVIDER MCP servers
resource: agentmemory://observation/obs_mtf94fsi_b883d581b602
tags: ["quick_commands", "model selection routing", "MCP server selection", "/route command", "/classify command", "search"]
timestamp: 2026-08-30T03:30:14.123771+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

A session_search for "optimize suggestion MODEL PROVIDER MCP servers" returned historical session data explaining how /route and /classify work as advisory quick_commands in the Hermes config. /route recommends the cheapest viable model/provider based on task classification, while the companion command handles MCP server selection. Both are wired into all profiles and require user acceptance to apply.

## Facts
- Session ID 20260829_191803_7233ac, model tencent/hy3:free, title "Explain /classify and /rout usage"
- /route is a quick_command that classifies prompts into task type + difficulty tier and recommends cheapest viable provider/model
- /route output fields: TASK_TYPE (cheap|general|code|research), TARGET_TIER (1-3), PROVIDER+MODEL, REASON, COST_SIGNAL (free|low|medium), REPROMPT
- /classify and /route are complementary "trim the tool surface" commands — one picks model, the other picks MCP servers; both are advisory (suggest, user accepts)
- Both commands are wired as quick_commands in every profile including default, accessible from slash menu in any chat
- Config files checked: ~/.hermes/config.yaml and ~/.hermes/profiles/*/config.yaml via grep for quick_commands|route|classify|optimize
- Tool calls in session included skill_view for classify, model-selection-routing, optimize and search_files for classify/route patterns

## Concepts
- quick_commands
- model selection routing
- MCP server selection
- /route command
- /classify command

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/*/config.yaml`

_Importance: 5 · Confidence: 1_
