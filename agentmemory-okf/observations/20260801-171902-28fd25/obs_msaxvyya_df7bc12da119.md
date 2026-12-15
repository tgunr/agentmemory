---
type: Error
title: Skill edit failed: malformed frontmatter
description: Attempting to update agentmemory-mcp-tools skill documentation
resource: agentmemory://observation/obs_msaxvyya_df7bc12da119
tags: ["YAML frontmatter", "MCP tools", "skill management", "error"]
timestamp: 2026-08-01T22:24:56.236988+00:00
source: agentmemory
session_id: 20260801_171902_28fd25
importance: 3
confidence: 1
---
# Summary

The attempt to update the description for the agentmemory-mcp-tools skill failed because the provided content's YAML frontmatter was not correctly closed with a '---' delimiter. The tool requires valid frontmatter structure to process the edit.

## Facts
- Action: skill_manage edit
- Error: SKILL.md frontmatter is not closed. Ensure you have a closing '---' line.
- Target skill: agentmemory-mcp-tools

## Concepts
- YAML frontmatter
- MCP tools
- skill management

## Files
- `agentmemory-mcp-tools`

_Importance: 3 · Confidence: 1_
