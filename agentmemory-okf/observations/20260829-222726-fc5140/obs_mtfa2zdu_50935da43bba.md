---
type: CommandRun
title: skill_manage write_file refused for skill 'classify'
description: Curator management required for autonomous writes
resource: agentmemory://observation/obs_mtfa2zdu_50935da43bba
tags: ["skill curation", "user-owned skills", "curator-managed skills", "MCP config profile targeting", "commandrun"]
timestamp: 2026-08-30T03:57:05.823133+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

The skill_manage tool attempted to write an MCP configuration guidance file for the user-owned 'classify' skill, but the operation was refused because the skill is not curator-managed (created_by=None). Autonomous curation is blocked for user-owned skills unless explicitly adopted. The intended file would have documented profile-aware config resolution to prevent silent invisible MCP applies to the root config instead of the active profile config.

## Facts
- Tool: skill_manage, action: write_file, skill name: classify
- Target path: references/mcp-config-profile-targeting.md
- Result: success=false, error="Refusing background curator write_file for skill 'classify': the skill is not curator-managed (created_by=None)."
- Remediation: run `hermes curator adopt classify` to opt the skill into curator management.
- Blocked content documented MCP config targeting rules: root vs active profile resolution, `--config` override, HERMES_PROFILE env, and never-disable rule for agentmemory/context7 core servers.

## Concepts
- skill curation
- user-owned skills
- curator-managed skills
- MCP config profile targeting

## Files
- `references/mcp-config-profile-targeting.md`

_Importance: 5 · Confidence: 1_
