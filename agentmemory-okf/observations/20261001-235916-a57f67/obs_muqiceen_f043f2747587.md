---
type: CommandRun
title: List Hermes tools enabled/disabled status
description: Inspected local Hermes tool configuration via terminal command
resource: agentmemory://observation/obs_muqiceen_f043f2747587
tags: ["Hermes tools", "tool enablement", "CLI inspection", "capability inventory", "commandrun"]
timestamp: 2026-10-02T05:13:32.397443+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 2
confidence: 1
---
# Summary

Ran `hermes tools list` to inventory available tooling and its enablement state. Most core capabilities (web, browser, terminal, file, code execution, memory, delegation, scheduling) are enabled, while speech-to-text, Home Assistant, Spotify, Yuanbao, and A2A are disabled. This helps determine what capabilities are available for subsequent tasks.

## Facts
- Enabled tools: web, browser, terminal, file, code_execution, vision, video, image_gen, video_gen, x_search, tts, skills, todo, kanban, memory, context_engine, session_search, connections, clarify, delegation, cronjob, computer_use, web-search-plus
- Disabled tools: stt, homeassistant, spotify, yuanbao, a2a
- Command exited with code 0 and produced a tool inventory listing with check/cross markers

## Concepts
- Hermes tools
- tool enablement
- CLI inspection
- capability inventory

_Importance: 2 · Confidence: 1_
