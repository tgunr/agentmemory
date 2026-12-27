---
type: file_edit
title: Update agentmemory wrapper path in SKILL.md
description: Corrected the MCP server command path for the Hermes agentmemory integration.
resource: agentmemory://observation/obs_mt5kwdtn_98cdf8e291b2
tags: ["agentmemory MCP integration", "Hermes skills", "wrapper script path correction", "file_edit"]
timestamp: 2026-08-23T09:02:11.960374+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 3
confidence: 1
---
# Summary

A path correction was applied to the Hermes agentmemory integration skill so the MCP server points to the active wrapper script under agentmemory-hooks. This avoids referencing the outdated kilo-hooks path and keeps the skill configuration consistent with the current setup.

## Facts
- Edited /Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md.
- Changed the agentmemory MCP server command from /Volumes/AI/agentmemory-kilo-hooks/agentmemory-wrapper.sh to /Volumes/AI/agentmemory-hooks/agentmemory-wrapper.sh.
- Patch reported success: true; lint was skipped because the target is a Markdown file.

## Concepts
- agentmemory MCP integration
- Hermes skills
- wrapper script path correction

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md`

_Importance: 3 · Confidence: 1_
