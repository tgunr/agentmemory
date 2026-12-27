---
type: CommandRun
title: Hermes Agent update and fleet restart completed
description: Ran hermes update in ~/.hermes/hermes-agent; agent already up to date, pending gateway restart executed
resource: agentmemory://observation/obs_mtbjvopf_2ec9ae33c71d
tags: ["hermes agent", "fleet restart", "gateway restart", "git pull", "npx cache", "commandrun"]
timestamp: 2026-08-27T13:20:16.848205+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 4
confidence: 1
---
# Summary

The Hermes Agent update command was executed and reported the agent was already up to date on branch tg-main at commit 5bb6ed2f86. A pending fleet restart was then performed because a previous update had not restarted running gateways. Gateway PID 71278 was stopped with in-flight run draining and the service was restarted successfully.

## Facts
- Command: cd ~/.hermes/hermes-agent && hermes update 2>&1 | tail -80
- Exit code: 0
- Branch: tg-main at commit 5bb6ed2f86; already up to date
- Fleet: 2 running service(s) across profiles: default
- Gateway PID 71278 stopped with in-flight run draining (up to 180s), then service restarted
- Pending fleet restart completed successfully

## Concepts
- hermes agent
- fleet restart
- gateway restart
- git pull
- npx cache

## Files
- `~/.hermes/hermes-agent`

_Importance: 4 · Confidence: 1_
