---
type: CommandRun
title: skills_list returned available agent capabilities
description: Tool introspection of registered skills and their categories
resource: agentmemory://observation/obs_ms6i2ht3_9716bf0db91a
tags: ["skills registry", "capability discovery", "MCP tools", "Hermes agent", "agentmemory", "commandrun"]
timestamp: 2026-07-29T19:51:02.050842+00:00
source: agentmemory
session_id: 20260729_083331_2ab38b
importance: 3
confidence: 1
---
# Summary

A skills_list call enumerated all available skills for the agent, showing names, descriptions, and categories. This provides a capability inventory for tool selection across memory, macOS automation, creative tools, data science, and debugging domains. The output was truncated, so not all skills are visible.

## Facts
- Tool: skills_list with empty input {} returned success: true
- Skills array includes agentmemory-mcp-tools, cross-profile-notification-patterns, hermes-service-debugging
- Categories observed: null, apple, autonomous-ai-agents, creative, data-science, debugging
- Apple-category skills: apple-notes, imessage, macos-computer-use
- Autonomous-ai-agents skills include: agentmemory-hermes-bridge, computer-use, hermes-agent, local-model-providers, profile-management
- Output was truncated at hermes-profile-debugging skill entry

## Concepts
- skills registry
- capability discovery
- MCP tools
- Hermes agent
- agentmemory

## Files
- `skills_list tool output`

_Importance: 3 · Confidence: 1_
