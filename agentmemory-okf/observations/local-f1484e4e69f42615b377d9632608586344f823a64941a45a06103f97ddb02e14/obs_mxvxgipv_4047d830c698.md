---
type: CommandRun
title: Extracted memory tool schemas from agentmemory plugin
description: Ran sed to view lines 399-500 of agentmemory/__init__.py
resource: agentmemory://observation/obs_mxvxgipv_4047d830c698
tags: ["agentmemory plugin", "memory tool schemas", "tool call handling", "commandrun"]
timestamp: 2026-12-20T14:14:36.738646+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

A post_tool_call hook captured the output of execute_code running sed on the agentmemory plugin source. The output revealed the tool schemas and partial handle_tool_call implementation for three long-term memory tools (recall, save, search), showing how they validate arguments and construct payloads with project and agent identity scoping.

## Facts
- File path: ~/.hermes/profiles/develop/plugins/agentmemory/__init__.py
- Three tool schemas defined: memory_recall, memory_save, memory_search
- memory_recall params: query (required), project, agentId, targetLayer (all/memory/observation), limit (default 10)
- memory_save params: content (required), concepts, files, project, agentId, type (pattern/preference/architecture/bug/workflow/fact)
- memory_search params: query (required), project, agentId, targetLayer (all/memory/observation), limit (default 5)
- handle_tool_call validates tool name is one of the three, args must be a dict, key field must be non-empty string
- Payload includes project and agentId from self._project and self._agent_id
- Output was truncated at 5000 characters

## Concepts
- agentmemory plugin
- memory tool schemas
- tool call handling

## Files
- `~/.hermes/profiles/develop/plugins/agentmemory/__init__.py`

_Importance: 5 · Confidence: 1_
