---
type: CommandRun
title: Inspected classify SKILL.md and grep'd MCP/ollama_router references
description: Ran sed and grep in ~/.hermes to review MCP server classification logic and references
resource: agentmemory://observation/obs_mxz2idiw_6502148a110c
tags: ["MCP server classification", "label-to-server mapping", "config.yaml MCP servers", "ollama-router", "cloudflare MCP", "commandrun"]
timestamp: 2026-12-22T18:59:19.928055+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

An agent explored the autonomous-ai-agents classify skill documentation and searched for MCP server/ollama-router references across skills. The output revealed the label-to-server mapping table, the 22-server config.yaml count with basic-memory and ollama-router disabled, dual-location maintenance requirements for the mapping table, and several cross-skill references to cloudflare MCP and ollama_router process management.

## Facts
- Terminal command ran for 3132ms with status ok, no error
- Viewed ~/.hermes/shared-skills/autonomous-ai-agents/classify/SKILL.md lines 70-110 containing label→server mapping table
- Label mappings: redmine→redmine, git→git, desktop-commander→desktop-commander+macos-community, brave-search→brave-search, basic-memory→basic-memory+docmost, context7→context7, sequential-thinking→sequential-thinking, apple→apple-mcp+iMpec, none→(all disabled)
- config.yaml has 22 MCP servers (20 enabled, 2 disabled: basic-memory and ollama-router); classify skill toggles enabled flag only
- Maintenance rule: label→server table must be synced in scripts/classify.py (LABEL_TO_SERVERS) and ~/.config/kilo/command/classify.md
- /optimize is a separate skill combining router.py and classify.py into one pass
- Grep found references: reverse-proxy-debug uses mcp__cloudflare__execute (zone ae182fdb04084b844565051bcdadcf4b), kilo-code-integration kills ollama_router via pkill, hermes-profile-sync references ollama-router

## Concepts
- MCP server classification
- label-to-server mapping
- config.yaml MCP servers
- ollama-router
- cloudflare MCP

## Files
- `~/.hermes/shared-skills/autonomous-ai-agents/classify/SKILL.md`
- `scripts/classify.py`
- `~/.config/kilo/command/classify.md`
- `skills/devops/reverse-proxy-debug/SKILL.md`
- `skills/devops/reverse-proxy-debug/references/pve-apache-vhosts.md`
- `skills/integrations/kilo-code-integration/references/macmlx-provider-timeout.md`
- `skills/autonomous-ai-agents/hermes-profile-sync/SKILL.md`

_Importance: 5 · Confidence: 1_
