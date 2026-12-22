---
type: CommandRun
title: Hermes configuration status and key values retrieved
description: Terminal command checking Hermes config version and specific settings
resource: agentmemory://observation/obs_muqigxl2_e9044dd610e4
tags: ["Hermes configuration", "hermes config check", "API key validation", "compression threshold", "commandrun"]
timestamp: 2026-10-02T05:17:03.876247+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 3
confidence: 1
---
# Summary

Ran hermes config check and retrieved specific configuration values. The configuration is valid at version 49. Two optional API keys are present (OpenRouter and Gemini), while five are missing. Key operational thresholds were retrieved: compression at 0.5, max agent turns at 60, and max in-progress kanban items at 1.

## Facts
- Config version: 49 (valid)
- Present optional keys: OPENROUTER_API_KEY, GEMINI_API_KEY
- Missing optional keys: NOUS_BASE_URL, HERMES_ANON_API_SECRET, GOOGLE_API_KEY, GEMINI_BASE_URL, VERTEX_CREDENTIALS_PATH
- compression.threshold = 0.5
- agent.max_turns = 60
- kanban.max_in_progress = 1
- Exit code: 0, no errors

## Concepts
- Hermes configuration
- hermes config check
- API key validation
- compression threshold

## Files
- `~/.hermes/config`

_Importance: 3 · Confidence: 1_
