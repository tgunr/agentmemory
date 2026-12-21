---
type: Error
title: Memory write rejected: exceeds 4,096 char limit
description: post_tool_call hook on memory target
resource: agentmemory://observation/obs_mta5uaj4_c45b6d8bbd53
tags: ["memory limit", "Hermes agent configuration", "mini.local gateway", "error"]
timestamp: 2026-08-26T13:59:31.022051+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 5
confidence: 1
---
# Summary

A memory compression batch tried to replace the Hermes 2-Mac system entry and append mini-suspend memory guidance, but was rejected because the resulting memory would exceed the 4,096 character hard limit at 4,362 chars. The existing memory holds detailed Hermes agent configuration including live model specs, secrets handling policy, and update workflows, so entries must be shortened or removed before retrying.

## Facts
- Memory batch attempted 2 operations: replace Hermes 2-Mac entry + add mini-suspend guidance
- Result: 4,362/4,096 chars — over limit, all operations rejected
- Replace updated gateway runtime: mini.local, PID ~31753, ~540MB RSS, `/opt/homebrew/Caskroom/miniconda/base/bin/python3.13 -m tui_gateway.entry`, active plist `ai.hermes.gateway-ollama`
- Add warned against `pkill -f` from bash loops (self-matches argv, kills SSH session); listed safe apps to quit for RAM
- Existing entries cover /tq14 (Qwen3-14B-TQ4 on :8080), /tq27 (serve_vlm on :8083), secrets handling, MCP router retired, hermes-agent tg-main workflow

## Concepts
- memory limit
- Hermes agent configuration
- mini.local gateway

_Importance: 5 · Confidence: 1_
