---
type: CommandRun
title: Checked worker model resolution and kanban config status
description: hermes CLI in ~/.hermes
resource: agentmemory://observation/obs_muqocs4z_0fbea2140619
tags: ["Hermes configuration", "worker profile", "model provider resolution", "commandrun"]
timestamp: 2026-10-02T08:01:47.889835+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 3
confidence: 1
---
# Summary

The command verified that the worker profile uses kilocode with the kilo-auto/free model and that the main Hermes configuration is version 49 with expected API keys available.

## Facts
- Worker profile model.default resolves to kilo-auto/free
- Worker profile model.provider resolves to kilocode
- hermes config check reports config version 49
- OPENROUTER_API_KEY and GEMINI_API_KEY are present; NOUS_BASE_URL, HERMES_ANON_API_SECRET, GOOGLE_API_KEY, GEMINI_BASE_URL, and VERTEX_CREDENTIALS_PATH are unset

## Concepts
- Hermes configuration
- worker profile
- model provider resolution

## Files
- `~/.hermes`

_Importance: 3 · Confidence: 1_
