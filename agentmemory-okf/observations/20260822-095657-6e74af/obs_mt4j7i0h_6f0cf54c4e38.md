---
type: Search
title: Agent skills inventory retrieved via skills_list
description: Listed available agent skills with names, descriptions, and categories
resource: agentmemory://observation/obs_mt4j7i0h_6f0cf54c4e38
tags: ["skills inventory", "agent capabilities", "skills_list", "macOS automation", "Hermes agent", "search"]
timestamp: 2026-08-22T15:27:05.197282+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 2
confidence: 1
---
# Summary

The skills_list tool was invoked with no parameters and returned a success response containing an inventory of available agent skills, each with a name, description, and optional category. The list covers exploratory QA, naming assistance, macOS desktop automation, and Hermes agent configuration, but the response was truncated before all skills were shown.

## Facts
- skills_list was called with empty input and returned success=true
- Returned skills include dogfood (exploratory QA), name-assistant, project-name-master, terminal-tool-selection (Desktop Commander shell), parked-mode, session-discipline
- Apple-related skills include bettertouchtool, macos-computer-use, macos-integrations
- Autonomous AI agent skills include hermes-agent, hermes-self-hosted, hermes-webui, hermes-workspace-context, mcp-router-guide, computer-use, ollama-provider-troubleshooting
- Categories observed: agent-behavior, apple, autonomous-ai-agents, behavioral
- Output was truncated mid-list after the vectr skill entry

## Concepts
- skills inventory
- agent capabilities
- skills_list
- macOS automation
- Hermes agent

_Importance: 2 · Confidence: 1_
