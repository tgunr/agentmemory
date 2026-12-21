---
type: FileRead
title: Read Hermes shop profile config.yaml (lines 350+)
description: post_tool_call hook from read_file tool
resource: agentmemory://observation/obs_mucx73hm_cf62d2909f3e
tags: ["Hermes config", "YAML configuration", "memory system", "agent delegation", "skills management", "TTS/STT configuration", "fileread"]
timestamp: 2026-09-22T17:00:32.743144+00:00
source: agentmemory
session_id: 20260922_115857_40ab10
importance: 4
confidence: 1
---
# Summary

Read lines 350+ of the Hermes shop profile YAML config, revealing memory, delegation, skills, TTS/STT, and UI settings. The config shows a built-in memory provider with write approval disabled, an orchestrator with child delegation limits, and multiple TTS provider configurations including ElevenLabs voice ID pNInz6obpgDQGcFmaJgB.

## Facts
- File path: /Users/davec/.hermes/profiles/shop/config.yaml
- Read offset: 350, limit: 235 lines, output truncated at line 500
- Memory config: memory_enabled true, user_profile_enabled true, write_approval false, memory_char_limit 2200, user_char_limit 1375, provider builtin
- Delegation config: orchestrator_enabled true, max_concurrent_children 10, max_spawn_depth 1, inherit_mcp_toolsets true
- Skills: external_dirs includes /Users/davec/sources/hermes-knowledge/skills; disabled: airtable, claude-code, codex, kanban, media-tools
- TTS configured for edge, elevenlabs, openai, gemini, xai, mistral, neutts, piper; use_gateway false
- STT enabled true, provider local; TTS provider edge, voice en-US-AriaNeural
- UI settings: skin slate, language en, tui_status_indicator kaomoji, streaming true

## Concepts
- Hermes config
- YAML configuration
- memory system
- agent delegation
- skills management
- TTS/STT configuration

## Files
- `/Users/davec/.hermes/profiles/shop/config.yaml`

_Importance: 4 · Confidence: 1_
