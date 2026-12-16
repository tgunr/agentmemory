---
type: Error
title: Failed to create agentmemory-mcp-tools skill
description: Skill creation via skill_manage tool failed
resource: agentmemory://observation/obs_msaxu6ql_d9dd52a6bebe
tags: ["skill management", "YAML frontmatter", "MCP tools", "agentmemory", "error"]
timestamp: 2026-08-01T22:23:33.013068+00:00
source: agentmemory
session_id: 20260801_171902_28fd25
importance: 3
confidence: 1
---
# Summary

The attempt to register a new skill for managing agentmemory MCP tools failed because the provided content lacked the required YAML frontmatter. The tool requires skills to follow a specific documentation format starting with '---'.

## Facts
- Action: create skill "agentmemory-mcp-tools"
- Error: SKILL.md must start with YAML frontmatter (---)
- The skill content was intended to be a map of agentmemory MCP tools and parameters

## Concepts
- skill management
- YAML frontmatter
- MCP tools
- agentmemory

_Importance: 3 · Confidence: 1_
