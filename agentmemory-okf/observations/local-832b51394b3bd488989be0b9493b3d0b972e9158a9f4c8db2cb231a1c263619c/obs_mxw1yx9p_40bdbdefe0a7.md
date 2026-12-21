---
type: CommandRun
title: Hermes gateway state inspection
description: Terminal command read gateway_state.json, socket, and pid files
resource: agentmemory://observation/obs_mxw1yx9p_40bdbdefe0a7
tags: ["Hermes gateway", "platform adapters", "Discord adapter unavailable", "gateway state monitoring", "commandrun"]
timestamp: 2026-12-20T16:20:53.869857+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the Hermes gateway state files and confirmed the gateway is running with pid 2874844 and 3 active agents. Telegram and email platforms are connected, while Discord is retrying due to an unavailable adapter and needs attention. The session store is healthy and four profiles are being served.

## Facts
- Command exited with code 0 and status ok
- Gateway pid is 2874844, kind hermes-gateway, state running, restart_requested false
- Active agents: 3
- Telegram platform: connected; Email platform: connected
- Discord platform: retrying with error adapter_unavailable, needs_attention true
- Session store status: ok
- Code version 1.0.7, code_sha 364f6582025d4c9c85690e1030924699f175b02d
- Served profiles: default, ctc, free, systems
- Gateway socket exists at /home/davec/.hermes/gateway.sock
- State updated at 2026-12-20T16:20:52.728807+00:00

## Concepts
- Hermes gateway
- platform adapters
- Discord adapter unavailable
- gateway state monitoring

## Files
- `/home/davec/.hermes/gateway_state.json`
- `/home/davec/.hermes/gateway.sock`
- `/home/davec/.hermes/gateway.pid`

_Importance: 4 · Confidence: 1_
