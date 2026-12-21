---
type: CommandRun
title: Inspected Hermes profile directory and compared top-level vs default profile configs
description: Explored ~/.hermes/profiles/default/ and diffed its config.yaml against ~/.hermes/config.yaml
resource: agentmemory://observation/obs_mt4mua2d_5a8f4b014412
tags: ["Hermes agent profiles", "YAML config diff", "profile resolution", "config.yaml configuration", "commandrun"]
timestamp: 2026-08-22T17:08:46.833688+00:00
source: agentmemory
session_id: 20260822_120739_79f0ac
importance: 4
confidence: 1
---
# Summary

An inspection command listed the Hermes default profile directory and compared its config.yaml with the top-level config.yaml, revealing that the top-level config carries the full agent settings and personality definitions while the profile config is minimal. The grep for profile resolution in hermes-agent config.py produced nothing, indicating the profile logic may live elsewhere in the codebase. This matters for understanding which config actually governs the active profile.

## Facts
- ~/.hermes/profiles/default/ contains config.yaml (1766 bytes, modified Aug 22 10:13), config.yaml.bak.agentmemory-fix (268 bytes), projects.db (40960 bytes), projects.yaml (4989 bytes), state.db (221184 bytes), SOUL.md (513 bytes), plus directories audio_cache, cache, cron, hooks, image_cache, logs, memories, pairing, plugins, sessions, and skills.
- Normalized YAML diff shows ~/.hermes/config.yaml (192 lines, _config_version: 38) defines agent settings such as api_max_retries: 3, clarify_timeout: 600, max_turns: 150, gateway_timeout/gateway_timeout_warning/gateway_notify_interval, and personalities (catgirl, concise, creative, helpful, hype, kawaii, noir, philosopher), none of which appear in profiles/default/config.yaml (diff output 1,192d0 shows all top-level lines as deletions).
- grep for "profiles" in ~/.hermes/hermes-agent/src/hermes/config.py returned no matches, so the profile resolution logic was not located in that file.

## Concepts
- Hermes agent profiles
- YAML config diff
- profile resolution
- config.yaml configuration

## Files
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/config.yaml`
- `~/.hermes/hermes-agent/src/hermes/config.py`

_Importance: 4 · Confidence: 1_
