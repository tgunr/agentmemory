---
type: Error
title: Skill creation rejected: description exceeds 60-char budget
description: skill_manage create, category autonomous-ai-agents
resource: agentmemory://observation/obs_mtfa3sdm_061f4dc71d29
tags: ["skill management", "Hermes MCP config", "active profile vs root config", "error"]
timestamp: 2026-08-30T03:57:43.392962+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

The agent attempted to create the hermes-mcp-config skill documenting correct Hermes MCP config file targeting (active profile vs root trap), but skill_manage rejected it because the YAML description was 232 characters, exceeding the 60-character system-prompt budget. The skill body contains critical guidance: never disable core servers agentmemory and context7, verify target config before writing, use dry-run first, and resolve config via the active profile directory rather than root.

## Facts
- Skill name: hermes-mcp-config, version 1.0.0, author Hermes Agent
- Creation failed: description field is 232 chars, system-prompt budget is 60 chars (one sentence, trigger first, ends with period)
- Desktop panel reads ~/.hermes/profiles/<active>/config.yaml, not root ~/.hermes/config.yaml
- Core servers agentmemory and context7 must never be set to enabled: false
- Error instructs to move detail into skill body, keep description under 60 chars

## Concepts
- skill management
- Hermes MCP config
- active profile vs root config

## Files
- `~/.hermes/profiles/<active>/config.yaml`
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
