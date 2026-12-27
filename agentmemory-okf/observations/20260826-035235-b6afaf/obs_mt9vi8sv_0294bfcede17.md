---
type: FileRead
title: Read Hermes develop config.yaml lines 430-549
description: Configuration for TTS, STT, voice, memory, delegation, skills, and curator
resource: agentmemory://observation/obs_mt9vi8sv_0294bfcede17
tags: ["YAML configuration", "Hermes AI agent profile", "text-to-speech", "speech-to-text", "agent memory", "skill delegation", "fileread"]
timestamp: 2026-08-26T09:10:12.749484+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

Read a slice of the Hermes develop profile YAML configuration covering TTS/STT providers, voice input settings, memory and delegation subsystems, disabled skills list, and curator settings. The file is 1043 lines total; this read captured lines 430-549 and indicates more content remains at offset 550.

## Facts
- Path: /Users/davec/.hermes/profiles/develop/config.yaml
- Lines read: 430-549 of 1043 total lines (truncated, offset 430, limit 120)
- TTS providers configured: mistral (voxtral-mini-tts-2603), neutts (neuphonic/neutts-air-q4-gguf on cpu), piper (en_US-lessac-medium, use_gateway: true)
- STT provider: openai (whisper-1); mistral-nemo:latest and elevenlabs scribe_v2 also configured
- Voice: record_key ctrl+b, max_recording_seconds 120, auto_tts false, beep_enabled true
- Memory: provider agentmemory, enabled true, write_approval false, char limits 2200/1375
- Delegation: orchestrator_enabled true, max_iterations 250, max_concurrent_children 10, max_spawn_depth 1
- Skills external dir: /Users/davec/sources/hermes-knowledge/skills; 37 skills disabled including airtable, arxiv, claude-code, codex, obsidian, youtube-content
- Curator: enabled true, interval_hours 168, min_idle_hours 2
- Context engine: compressor; human_delay mode off

## Concepts
- YAML configuration
- Hermes AI agent profile
- text-to-speech
- speech-to-text
- agent memory
- skill delegation

## Files
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 4 · Confidence: 1_
