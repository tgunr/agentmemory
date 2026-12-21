---
type: CommandRun
title: skill_manage patch failed: autonomous-ai-agents/optimize not found
description: Tool call returned error in active profile 'default'
resource: agentmemory://observation/obs_mtf3m3ek_d2b270513cec
tags: ["skill management", "profile configuration", "HERMES_HOME", "MCP toggle", "apply_classify.py", "commandrun"]
timestamp: 2026-08-30T00:56:00.185274+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 4
confidence: 1
---
# Summary

A post_tool_call observation shows skill_manage failed to patch the autonomous-ai-agents/optimize skill because it does not exist in the active 'default' profile. The attempted patch would have added documentation about MCP toggle caveats shared with /classify, including warnings about HERMES_HOME profile resolution and the absence of hermes mcp reload. The system suggested running skills_list() to discover available skills.

## Facts
- Tool: skill_manage with action "patch" targeting skill "autonomous-ai-agents/optimize"
- Error: Skill 'autonomous-ai-agents/optimize' not found in active profile 'default'
- Suggested remediation: Use skills_list() to see available skills
- Patch attempted to insert MCP toggle caveats before "## Related commands"
- Caveats warn about multi-profile trap with HERMES_HOME and missing hermes mcp reload command
- Alternative reload methods: /reload-mcp now chat command or toggling MCP off/on in Desktop settings

## Concepts
- skill management
- profile configuration
- HERMES_HOME
- MCP toggle
- apply_classify.py

## Files
- `autonomous-ai-agents/optimize`

_Importance: 4 · Confidence: 1_
