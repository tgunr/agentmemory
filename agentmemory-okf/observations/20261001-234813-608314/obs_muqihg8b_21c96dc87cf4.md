---
type: CommandRun
title: Hermes profile list and profiles directory inspection
description: Nine profiles listed; six share email credential with default
resource: agentmemory://observation/obs_muqihg8b_21c96dc87cf4
tags: ["Hermes profiles", "gateway migration", "credential sharing", "commandrun"]
timestamp: 2026-10-02T05:17:28.040567+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 5
confidence: 1
---
# Summary

Ran `hermes profile list` and listed the profiles directory. All nine gateways are running, but six non-default profiles share their email credential with default, which blocks multiplexed gateway migration until each gets its own bot or the token is removed.

## Facts
- Profiles: default, ai, cc, designer, ollama, personal, ranch, shop, systems (9 total)
- Gateway status: all profiles running
- Models: default/designer/systems = kilo-auto/efficient; ai/personal/shop = tencent/hy3:free; cc = poolside/laguna-s-2.1:free; ranch = kilo-auto/balanced; ollama = /Users/davec/MCP_Local/tur (local)
- Aliases: ai, designer, personal, sys (systems)
- Profiles ai, cc, ollama, ranch, shop, systems share email credential with default
- Shared credential warning: bot can only belong to one profile; multiplexed gateway parks duplicate and `hermes gateway migrate --multiplex` refuses until resolved
- Profiles directory: /Users/davec/.hermes/profiles/

## Concepts
- Hermes profiles
- gateway migration
- credential sharing

## Files
- `/Users/davec/.hermes/profiles/`

_Importance: 5 · Confidence: 1_
