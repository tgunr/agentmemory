---
type: CommandRun
title: List Hermes toolsets and MCP servers
description: Ran `hermes tools list` to inspect enabled/disabled tools
resource: agentmemory://observation/obs_mxz26qz9_448de8d3c1f8
tags: ["hermes CLI", "tool discovery", "MCP servers", "toolsets", "commandrun"]
timestamp: 2026-12-22T18:50:17.493667+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

Executed a terminal command to list available Hermes tools from the ~/.hermes directory. The output shows all built-in toolsets are enabled except stt (Speech-to-Text), several plugin toolsets are enabled, and numerous MCP servers are active with cloudflare having specific tool exclusions. This provides an inventory of available capabilities for the agent.

## Facts
- Command: cd ~/.hermes && timeout 60 hermes tools list 2&>1 | head -60
- Exit code 0, status ok, duration 4553ms, no error
- Built-in toolsets enabled: web, browser, terminal, file, code_execution, vision, video, image_gen, video_gen, x_search, tts, skills, todo, kanban, memory, session_search, connections, clarify, delegation, cronjob, computer_use
- Built-in toolset disabled: stt (Speech-to-Text)
- Plugin toolsets enabled: a2a, mobile_device, personal_assistant, reminders_kanban, web-search-plus, whiteboard
- MCP servers active: agentmemory, apple-mcp, basic-memory, browser-tools, canva, cloudflare (with exclusions), comfyui, docmost, hugging_face, iMCP, paypal, puppeteer, redmine, robinhood, stripe, zen, NextCloud, BTT, ollama-router

## Concepts
- hermes CLI
- tool discovery
- MCP servers
- toolsets

## Files
- `~/.hermes`

_Importance: 5 · Confidence: 1_
