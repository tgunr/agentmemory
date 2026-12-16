---
type: Error
title: skill_manage patch failed
description: Attempted to update agentmemory-mcp-tools skill documentation
resource: agentmemory://observation/obs_msaxtqsf_502ad15b8e3b
tags: ["tool patching", "skill management", "agentmemory MCP", "error"]
timestamp: 2026-08-01T22:23:12.344015+00:00
source: agentmemory
session_id: 20260801_171902_28fd25
importance: 3
confidence: 1
---
# Summary

An attempt was made to patch the skill definition for 'agentmemory-mcp-tools' to include its functional mapping. The operation failed because the patch action requires the exact existing string to be provided in the 'old_string' field for replacement.

## Facts
- Action 'patch' was used via skill_manage tool
- The error 'old_string is required for 'patch'' occurred
- The input provided an empty 'old_string' while attempting to add new content

## Concepts
- tool patching
- skill management
- agentmemory MCP

_Importance: 3 · Confidence: 1_
