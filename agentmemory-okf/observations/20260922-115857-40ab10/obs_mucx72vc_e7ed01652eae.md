---
type: FileRead
title: Read Hermes profile config.yaml lines 340-492
description: /Users/davec/.hermes/profiles/cc/config.yaml
resource: agentmemory://observation/obs_mucx72vc_e7ed01652eae
tags: ["Hermes agent configuration", "YAML config file", "TTS/STT providers", "agent delegation orchestrator", "memoria compresión / memory compression", "skills directory", "fileread"]
timestamp: 2026-09-22T17:00:31.941400+00:00
source: agentmemory
session_id: 20260922_115857_40ab10
importance: 5
confidence: 1
---
# Summary

Read the middle section of a Hermes AI agent YAML configuration file. The config covers TUI behavior, platform streaming flags, multi-provider TTS/STT settings, built-in memory with char limits, agent delegation/orchestrator settings, and an external skills directory path. No modifications were made.

## Facts
- File path: /Users/davec/.hermes/profiles/cc/config.yaml
- Read offset 340, limit 220; content covers lines 340-492
- TUI interface enabled with skin: slate, language: en, timestamps: false
- Platform streaming: telegram true, discord false
- TTS providers configured: edge, elevenlabs, openai, gemini, xai, mistral, neutts, piper; use_gateway: false
- STT enabled: true, provider: local (whisper-1 base model available)
- Memory: enabled true, provider: builtin, memory_char_limit: 2200, user_char_limit: 1375
- Context engine: compressor
- Delegation: orchestrator_enabled: true, subagent_auto_approve: false, max_concurrent_children: 10, max_spawn_depth: 1
- Skills external_dirs: /Volumes/alpha/sources/hermes-knowledge/skills; inline_shell: false

## Concepts
- Hermes agent configuration
- YAML config file
- TTS/STT providers
- agent delegation orchestrator
- memoria compresión / memory compression
- skills directory

## Files
- `/Users/davec/.hermes/profiles/cc/config.yaml`

_Importance: 5 · Confidence: 1_
