---
type: FileRead
title: Read Project README
description: Understanding telegram-warden architecture and setup
resource: agentmemory://observation/obs_mvw7wt9o_c4fcae319061
tags: ["Telegram Business API", "Secretary Mode", "Heuristic scoring", "LLM classifier", "Persona sanitization", "prompt-injection defence", "fileread"]
timestamp: 2026-10-31T09:47:48.392136+00:00
source: agentmemory
session_id: local-2d6a645cd3f3483338ff9185e927b4eb987d941f4fee231ff762f8b22227cf04
importance: 5
confidence: 1
---
# Summary

The README provides a comprehensive overview of the telegram-warden system, detailing its multi-layered scoring approach, persona sanitization, and the specific Telegram Business configuration required (Secretary Mode). It outlines the core logic files and the operational modes (dry run vs live).

## Facts
- Project name: telegram-warden
- Uses Telegram Business to reply as the user to screen DMs.
- Scoring logic: Heuristics (warden/scoring.py), LLM classifier via Kilo Code (warden/kilo.py), and Policy (warden/policy.py).
- Persona management: warden/persona.py sanitizes outbound text to prevent AI/scam detection.
- Requires Telegram Bot with "Secretary Mode" enabled to interact via Business API.
- Commands: ./bin/warden (serve, doctor, classify, simulate).

## Concepts
- Telegram Business API
- Secretary Mode
- Heuristic scoring
- LLM classifier
- Persona sanitization
- prompt-injection defence

## Files
- `/Users/davec/Desktop/telegram-warden/README.md`
- `warden/scoring.py`
- `warden/kilo.py`
- `warden/policy.py`
- `warden/persona.py`

_Importance: 5 · Confidence: 1_
