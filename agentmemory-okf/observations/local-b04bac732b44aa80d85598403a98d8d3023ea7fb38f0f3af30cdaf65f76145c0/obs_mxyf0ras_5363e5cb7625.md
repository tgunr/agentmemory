---
type: CommandRun
title: Hermes service port and config inspection
description: Terminal command checking listening processes and ~/.hermes/config.yaml
resource: agentmemory://observation/obs_mxyf0ras_5363e5cb7625
tags: ["Hermes", "port listening", "YAML configuration", "webapp", "gateway", "platforms", "commandrun"]
timestamp: 2026-12-22T08:01:46.804208+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 3
confidence: 1
---
# Summary

A terminal command checked for Hermes/Python listening sockets and inspected sections of ~/.hermes/config.yaml. It confirmed Hermes is running on 127.0.0.1:9120 and that the webapp config section matches that binding, while gateway and platforms sections were also retrieved for context.

## Facts
- Hermes process (pid=493143) is listening on 127.0.0.1:9120
- webapp section in ~/.hermes/config.yaml is enabled: true, host: "127.0.0.1", port: 9120 (line 1258)
- gateway section exists at line 307 with media_delivery_allow_dirs: [] and message_timestamps.enabled: false
- platforms section at line 777 shows telegram enabled: false and discord present
- Command completed successfully in 696ms with exit code 0 and no error

## Concepts
- Hermes
- port listening
- YAML configuration
- webapp
- gateway
- platforms

## Files
- `~/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
