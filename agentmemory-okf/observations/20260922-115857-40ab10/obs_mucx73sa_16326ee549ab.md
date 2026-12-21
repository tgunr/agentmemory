---
type: FileRead
title: Read Hermes AI agent config.yaml (lines 330-484)
description: /Users/davec/.hermes/profiles/ollama/config.yaml
resource: agentmemory://observation/obs_mucx73sa_16326ee549ab
tags: ["YAML configuration", "AI agent settings", "Hermes config", "fileread"]
timestamp: 2026-09-22T17:00:33.125952+00:00
source: agentmemory
session_id: 20260922_115857_40ab10
importance: 3
confidence: 1
---
# Summary

Read a section of the Hermes AI agent YAML configuration file covering TUI behavior, platform integrations, dashboard/auth settings, TTS/STT providers, memory, delegation, and skills configuration. The file contains extensive agent runtime preferences with multiple AI provider integrations and empty credential placeholders.

## Facts
- File path: /Users/davec/.hermes/profiles/ollama/config.yaml
- Read lines 330-484, content truncated at line 484
- TUI settings: streaming=true, timestamps=false, final_response_markdown=strip, persistent_output=true, max_lines=200
- Platform settings: telegram streaming=true, discord streaming=false
- Dashboard: theme=default, oauth and basic_auth fields empty, public_url empty
- Privacy: redact_pii=false
- TTS providers configured: edge (en-US-AriaNeural), elevenlabs, openai (gpt-4o-mini-tts), gemini, xai, mistral, neutts, piper; use_gateway=false
- STT: enabled=false, provider=local, whisper-1 for OpenAI
- Memory: memory_enabled=true, user_profile_enabled=true, write_approval=false, memory_char_limit=2200, user_char_limit=1375, nudge_interval=10, provider=builtin
- Delegation: orchestrator_enabled=true, max_concurrent_children=10, max_spawn_depth=1, subagent_auto_approve=false
- Skills external_dirs includes /Users/davec/sources/hermes-knowledge/skills; inline_shell=false

## Concepts
- YAML configuration
- AI agent settings
- Hermes config

## Files
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 3 · Confidence: 1_
