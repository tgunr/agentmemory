---
type: Error
title: Skill creation rejected: description exceeds 60-char limit
description: skill_manage create action for hermes-mcp-config
resource: agentmemory://observation/obs_mtfa452d_b4ddeb10b5d9
tags: ["skill management", "MCP config editing", "active profile vs root config", "Hermes configuration", "error"]
timestamp: 2026-08-30T03:57:59.841470+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

An attempt to create the hermes-mcp-config skill failed because its description exceeded the 60-character system-prompt budget. The skill covers critical Hermes MCP configuration guidance: targeting the active profile's config.yaml (~/.hermes/profiles/<active>/config.yaml) rather than root (~/.hermes/config.yaml), never disabling core servers agentmemory and context7, and using save-then-apply flows with dry-run testing.

## Facts
- Tool: skill_manage, action: create, category: autonomous-ai-agents
- Skill name: hermes-mcp-config, version: 1.0.0, author: Hermes Agent, license: MIT
- Error: Description is 65 chars; system-prompt budget is 60 chars (one sentence, trigger first, ends with a period)
- Skill index truncates descriptions over 60 chars to 57 chars + "...", destroying routing signal
- Guidance: move detail into skill body, keep description under 60 chars

## Concepts
- skill management
- MCP config editing
- active profile vs root config
- Hermes configuration

## Files
- `~/.hermes/profiles/<active>/config.yaml`
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
