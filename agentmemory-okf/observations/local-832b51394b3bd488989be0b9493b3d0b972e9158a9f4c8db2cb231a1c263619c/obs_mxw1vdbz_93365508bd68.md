---
type: CommandRun
title: Read Hermes free profile configuration YAML
description: Terminal command cat config.yaml | head -120 executed successfully
resource: agentmemory://observation/obs_mxw1vdbz_93365508bd68
tags: ["Hermes agent configuration", "YAML configuration file", "agent personalities", "auxiliary model routing", "commandrun"]
timestamp: 2026-12-20T16:18:08.063448+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 5
confidence: 1
---
# Summary

A terminal command read the first 120 lines of the Hermes free profile configuration YAML at /home/davec/.hermes/profiles/free/config.yaml. The command completed successfully, revealing agent runtime settings, personality definitions, approval policies, auxiliary model assignments, and bedrock integration settings. This configuration governs how the AI agent behaves across tool use, compression, and specialized subtasks.

## Facts
- Command: cat /home/davec/.hermes/profiles/free/config.yaml 2>/dev/null | head -120
- Exit code: 0, no error, duration 157ms
- Config version: 59
- Left core installed: homeassistant
- Agent settings include api_max_retries: 3, clarify_timeout: 600, max_turns: 100, reasoning_effort: high
- Three agent personalities defined: hype, kawaii, surfer
- Approval mode: smart, timeout: 600, cron_mode: deny
- Auxiliary section configures sub-models for compression, curator, kanban_decomposer, mcp, monitor, profile_describer, review, session_search, skills_hub, title_generation, triage_specifier, tts_audio_tags, vision, web_extract
- Bedrock discovery enabled with refresh_interval: 3600, guardrail trace: disabled

## Concepts
- Hermes agent configuration
- YAML configuration file
- agent personalities
- auxiliary model routing

## Files
- `/home/davec/.hermes/profiles/free/config.yaml`

_Importance: 5 · Confidence: 1_
