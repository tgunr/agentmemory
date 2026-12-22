---
type: Error
title: Curator write refused for user-owned skill 'optimize'
description: Autonomous curation blocked because skill is not curator-managed (created_by=None)
resource: agentmemory://observation/obs_mtfa3awc_e01a26707825
tags: ["autonomous curation", "MCP config targeting", "HERMES_PROFILE", "user-owned skills", "skill adoption", "error"]
timestamp: 2026-08-30T03:57:20.744883+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 4
confidence: 1
---
# Summary

The autonomous curator attempted to write documentation about MCP config profile targeting under skill 'optimize', but the write was refused because the skill is not curator-managed. User-owned skills require explicit adoption via `hermes curator adopt optimize` before autonomous curation can modify them. The rejected content covered critical MCP config targeting rules including profile resolution order and the never-disable server pin for agentmemory and context7.

## Facts
- skill_manage write_file action attempted on skill 'optimize' targeting references/mcp-config-profile-targeting.md
- Error: skill is not curator-managed (created_by=None); user-owned skills are off-limits to autonomous curation
- Required remediation: run `hermes curator adopt optimize` to opt the skill in
- Rejected content documented MCP config targeting: root vs active profile resolution priority
- MCP config priority: explicit --config > HERMES_PROFILE > HERMES_HOME inside profiles/ > HERMES_HOME root > legacy root config
- Protected servers: agentmemory and context7 must never be disabled (user pin); warn and require confirmation if a suggestion excludes them

## Concepts
- autonomous curation
- MCP config targeting
- HERMES_PROFILE
- user-owned skills
- skill adoption

## Files
- `references/mcp-config-profile-targeting.md`

_Importance: 4 · Confidence: 1_
