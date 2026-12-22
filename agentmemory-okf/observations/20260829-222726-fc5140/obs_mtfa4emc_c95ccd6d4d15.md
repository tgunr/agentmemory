---
type: Error
title: Skill creation rejected: description exceeds 60-character limit
description: skill_manage create action for hermes-mcp-config in autonomous-ai-agents category
resource: agentmemory://observation/obs_mtfa4emc_c95ccd6d4d15
tags: ["skill management", "Hermes MCP config resolution", "active profile vs root config", "yaml.safe_dump avoidance", "error"]
timestamp: 2026-08-30T03:58:12.223459+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

The agent attempted to create a skill named hermes-mcp-config via skill_manage with action create, but the operation failed because the skill description exceeded the 60-character system-prompt budget. The skill body contains important guidance about targeting the active profile config rather than root config when editing Hermes MCP server flags, avoiding yaml.safe_dump, protecting core servers (agentmemory, context7), and dry-run testing before live writes.

## Facts
- Skill name: hermes-mcp-config, version 1.0.0, author: Hermes Agent, license: MIT
- Error: Description is 68 chars; system-prompt budget requires 60 chars max (one sentence, trigger first, ends with period)
- Skill index truncates descriptions to 57 chars + "...", destroying routing signal
- Skill targets Hermes MCP config editing in active profile: ~/.hermes/profiles/<active>/config.yaml, not root ~/.hermes/config.yaml
- Config resolution priority: --config override > HERMES_PROFILE env > HERMES_HOME inside profiles/ > HERMES_HOME root with profiles/<active or default> > root legacy
- Core servers agentmemory and context7 must remain enabled: true; /classify or /optimize suggestions disabling them are classifier misfires requiring confirmation
- Never rewrite config.yaml with yaml.safe_dump — it strips comments and reorders keys; flip specific enabled: line only
- Always dry-run first and test on /tmp copy before live profile config writes

## Concepts
- skill management
- Hermes MCP config resolution
- active profile vs root config
- yaml.safe_dump avoidance

## Files
- `~/.hermes/profiles/<active>/config.yaml`
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
