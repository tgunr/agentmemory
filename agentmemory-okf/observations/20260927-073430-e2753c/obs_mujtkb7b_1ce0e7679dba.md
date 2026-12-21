---
type: CommandRun
title: Apple FM provider config found in kilo.jsonc
description: grep output from ~/.config/kilo/kilo.jsonc showing apple-fm provider block
resource: agentmemory://observation/obs_mujtkb7b_1ce0e7679dba
tags: ["Apple FM", "Foundation Models", "Neural Engine", "kilo.jsonc", "OpenAI-compatible API", "launchd daemon", "AI provider configuration", "commandrun"]
timestamp: 2026-09-27T12:53:14.033306+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 4
confidence: 1
---
# Summary

A terminal grep command located the apple-fm provider configuration in ~/.config/kilo/kilo.jsonc. The block defines a local Apple Foundation Models service running on localhost:8001 via a launchd daemon, using the OpenAI-compatible AI SDK to avoid VRAM contention with other local LLMs. This discovery reveals how the Kilo editor integrates with Apple's on-device Foundation Models infrastructure.

## Facts
- Command searched for "apple-fm" in ~/.config/kilo/kilo.jsonc using grep with context lines
- apple-fm provider block appears at lines 598-607+ in the JSONC config
- Provider uses npm package @ai-sdk/openai-compatible
- baseURL configured as http://localhost:8001/v1
- Comment describes it as Hermes aux provider: local Apple FM launchd daemon on :8001
- Comment notes Foundation Models on the Neural Engine with no VRAM contention with local LLMs
- Configuration includes a models.system sub-section

## Concepts
- Apple FM
- Foundation Models
- Neural Engine
- kilo.jsonc
- OpenAI-compatible API
- launchd daemon
- AI provider configuration

## Files
- `~/.config/kilo/kilo.jsonc`

_Importance: 4 · Confidence: 1_
