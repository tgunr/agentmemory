---
type: discovery
title: Skills catalog listed; 21+ skills visible before truncation
description: post_tool_call observation of skills_list output
resource: agentmemory://observation/obs_mskssc2r_16a9b36263f0
tags: ["skill catalog", "skills_list", "Hermes Agent", "macOS automation", "MCP router", "CNC CAM", "AgentMemory", "computer use", "discovery"]
timestamp: 2026-08-08T19:59:50.302668+00:00
source: agentmemory
session_id: 20260808_125857_de0ebf
importance: 2
confidence: 1
---
# Summary

Enumerated the available skill catalog, revealing the agent's installed knowledge base across apple, autonomous-ai-agents, cnc-cam, and creative categories plus a few uncategorized helpers. This matters for routing future tasks: Hermes Agent administration, macOS desktop automation, MCP routing, and Vectric/Affinity creative-CNC workflows are all pre-supported, and the catalog output was truncated so additional skills exist beyond those shown.

## Facts
- skills_list succeeded with no input arguments; output was truncated mid-catalog
- Uncategorized skills: dogfood (exploratory QA of web apps), name-assistant (standardized English naming for files/functions/projects), project-name-master
- Category "apple": bettertouchtool (BTT MCP server, triggers/actions, data file locations), macos-computer-use, macos-integrations (iMessage/SMS, Notes, Reminders, FindMy, launchd)
- Category "autonomous-ai-agents" includes: agentmemory-hermes-integration, computer-use, hermes-agent, hermes-self-hosted (Debian/ZFS server + AgentMemory + gateway bridging Mac MCP servers), hermes-webui (server.py on port 8787), hermes-workspace-context, mcp-router-guide, ollama-provider-troubleshooting, project-workspace-setup (CNC projects.yaml + directory + brief template), uncensored-llm-models
- Category "cnc-cam": vectric-cam (Aspire, VCarve, Cut2D toolpaths, post processors, tool databases)
- Category "creative": affinity-2 (merged mid-2026 vector/raster, masks, typography, export), humanizer (description truncated)
- computer_use tool availability is a trigger to load macos-computer-use / computer-use skills

## Concepts
- skill catalog
- skills_list
- Hermes Agent
- macOS automation
- MCP router
- CNC CAM
- AgentMemory
- computer use

_Importance: 2 · Confidence: 1_
