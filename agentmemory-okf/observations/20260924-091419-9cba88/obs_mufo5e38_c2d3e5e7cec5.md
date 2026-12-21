---
type: CommandRun
title: Configure Hermes auxiliary models to kilocode/kilo-auto/free
description: Bulk `hermes config set` of provider, model, and timeout for 8 auxiliary subsystems
resource: agentmemory://observation/obs_mufo5e38_c2d3e5e7cec5
tags: ["Hermes configuration", "auxiliary model provider routing", "kilocode provider", "kilo-auto/free model", "config schema validation", "service restart required", "commandrun"]
timestamp: 2026-09-24T15:10:35.152871+00:00
source: agentmemory
session_id: 20260924_091419_9cba88
importance: 5
confidence: 1
---
# Summary

Attempted to point every Hermes auxiliary task (session search, title generation, skills hub, approval, MCP, TTS audio tags, triage specifier, kanban decomposer) at the kilocode provider using the kilo-auto/free model, each with its own timeout. The values were written to /Users/davec/.hermes/config.yaml, but the session_search keys were flagged as unrecognized schema keys, and the running `hermes serve` process (pid 4955) must be manually restarted before any of these take effect.

## Facts
- Set auxiliary.session_search: provider=kilocode, model=kilo-auto/free, timeout=45
- Set auxiliary.title_generation: provider=kilocode, model=kilo-auto/free, timeout=20
- Set auxiliary.skills_hub: provider=kilocode, model=kilo-auto/free, timeout=45
- Set auxiliary.approval: provider=kilocode, model=kilo-auto/free, timeout=30
- Set auxiliary.mcp: provider=kilocode, model=kilo-auto/free, timeout=30
- Set auxiliary.tts_audio_tags: provider=kilocode, model=kilo-auto/free, timeout=30
- Set auxiliary.triage_specifier: provider=kilocode, model=kilo-auto/free, timeout=120
- Set auxiliary.kanban_decomposer: provider=kilocode, model=kilo-auto/free, timeout=60
- Config persisted to /Users/davec/.hermes/config.yaml
- Warning: all auxiliary.session_search.* keys reported as "not a recognized config key" — saved anyway but Hermes may not read them (use --force to skip notice)
- Repeated warning: serve [default] pid 4955 has a manual restart pending and may still serve pre-update code; owner must relaunch `hermes serve` / `hermes dashboard` (or reconnect Desktop for SSH backend)
- Command output was truncated mid-way through the auxiliary.mcp block

## Concepts
- Hermes configuration
- auxiliary model provider routing
- kilocode provider
- kilo-auto/free model
- config schema validation
- service restart required

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
