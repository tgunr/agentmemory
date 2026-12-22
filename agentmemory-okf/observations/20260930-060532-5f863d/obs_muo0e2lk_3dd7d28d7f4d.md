---
type: CommandRun
title: Toolset definitions extracted from toolsets.py
description: grep output showing toolset registry entries lines 79-192
resource: agentmemory://observation/obs_muo0e2lk_3dd7d28d7f4d
tags: ["toolset registry", "tool composition", "Hermes agent configuration", "commandrun"]
timestamp: 2026-09-30T11:15:24.964539+00:00
source: agentmemory
session_id: 20260930_060532_5f863d
importance: 5
confidence: 1
---
# Summary

A terminal grep command extracted toolset dictionary entries from toolsets.py, revealing a registry of named toolsets used by the Hermes agent. Each entry maps a name to a description, tool list, and optional included toolsets, enabling compositional toolkit configuration.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/toolsets.py
- Toolsets defined using _ts(name, description, tool_list, includes=[...]) pattern
- Entries include: web, search, x_search, vision, video, image_gen, video_gen, computer_use, terminal, skills, browser, cronjob, file, tts, todo, memory, context_engine, session_search, connections, project, bot_room, desktop_ui, setup, clarify, code_execution, delegation, homeassistant, kanban, discord, discord_admin, yuanbao, feishu_doc, feishu_drive, spotify, debugging, safe, coding
- debugging toolset includes ["web", "file"] with tools ["terminal", "process_manage"]
- safe toolset includes ["web", "vision", "image_gen"] with empty tool list []

## Concepts
- toolset registry
- tool composition
- Hermes agent configuration

## Files
- `/Users/davec/.hermes/hermes-agent/toolsets.py`

_Importance: 5 · Confidence: 1_
