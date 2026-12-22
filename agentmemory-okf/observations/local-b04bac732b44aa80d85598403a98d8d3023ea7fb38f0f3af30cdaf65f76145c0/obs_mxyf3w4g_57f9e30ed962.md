---
type: CommandRun
title: Hermes gateway identify query via Unix socket
description: Python script connected to ~/.hermes/gateway.sock and identified running gateway instance
resource: agentmemory://observation/obs_mxyf3w4g_57f9e30ed962
tags: ["Unix domain socket", "Hermes gateway", "inter-process communication", "identify protocol", "commandrun"]
timestamp: 2026-12-22T08:04:13.024212+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 5
confidence: 1
---
# Summary

A Python script connected to the Hermes gateway Unix socket and sent an identify verb. The gateway responded with runtime metadata including version 1.0.8, ready state, multiple served profiles, and API endpoint at http://127.0.0.1:9120. The command was auto-approved by a previously saved 'always' approval rule.

## Facts
- Socket exists at /home/davec/.hermes/gateway.sock
- Gateway protocol version 1, kind hermes-gateway, PID 493143
- Code version 1.0.8, code SHA a6a705983d77be85fa50121eb5f7768f4f6c321d
- Supervisor: systemd, profile: default, state: ready
- API origin: http://127.0.0.1:9120, instance ID: 6ea05081d2ea4800a87eb41b359b9e7b, authority epoch: 218
- Served profiles: default, ctc, free, systems
- Capabilities: session-authority-v1, durable-admission-v1, event-replay-v1
- Command auto-approved via previously saved 'always' approval rule

## Concepts
- Unix domain socket
- Hermes gateway
- inter-process communication
- identify protocol

## Files
- `/home/davec/.hermes/gateway.sock`

_Importance: 5 · Confidence: 1_
