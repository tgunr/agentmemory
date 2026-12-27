---
type: CommandRun
title: Searched hermes-cli codebase for youtube references
description: execute_code ran terminal grep commands and hermes tools list
resource: agentmemory://observation/obs_mxymfk42_78aa488bd517
tags: ["hermes cli", "youtube search", "tool catalog", "MCP servers", "commandrun"]
timestamp: 2026-12-22T11:29:14.642924+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 4
confidence: 1
---
# Summary

An execute_code tool ran grep commands to find youtube references in the hermes-cli codebase and listed available hermes tools. The only youtube match was in agent/onboarding_text.py within the _PAGE_TASKS tuple. This investigation likely aims to determine whether a youtube connector or tool exists in the hermes agent.

## Facts
- Searched for 'youtube' in plugins_cmd_catalog.py, web_routers/*.py, web_models.py — no matches found
- Found one 'youtube' reference in agent/onboarding_text.py line 211 inside _PAGE_TASKS tuple
- hermes tools list shows enabled built-in toolsets: web, browser, terminal, file, code_execution, vision, video, image_gen, video_gen, x_search, tts, skills, todo, kanban, memory, session_search, connections, clarify, delegation, cronjob, computer_use
- Disabled toolset: stt (Speech-to-Text)
- Enabled plugin toolsets: a2a, mobile_device, personal_assistant, reminders_kanban, web-search-plus, whiteboard
- Multiple MCP servers listed including agentmemory, apple-mcp, basic-memory, browser-tools, canva, cloudflare (with exclusions), comfyui, docmost, hugging_face, iMCP, paypal

## Concepts
- hermes cli
- youtube search
- tool catalog
- MCP servers

## Files
- `/home/davec/.hermes/hermes-agent/agent/onboarding_text.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/plugins_cmd_catalog.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/web_models.py`

_Importance: 4 · Confidence: 1_
