---
type: CommandRun
title: Changed memory.provider to builtin in Hermes config
description: Terminal command executed in ~/.hermes
resource: agentmemory://observation/obs_mtbkr0dx_adaf79622f23
tags: ["Hermes config", "memory provider", "configuration management", "commandrun"]
timestamp: 2026-08-27T13:44:38.323671+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 5
confidence: 1
---
# Summary

The user inspected the root Hermes config and found memory.provider set to "nous" at line 3, then changed it to "builtin" using the hermes CLI config set command. The operation succeeded with exit code 0, updating /Users/davec/.hermes/config.yaml.

## Facts
- memory.provider was set to "nous" at line 3 of config.yaml
- Ran hermes config set memory.provider builtin which succeeded
- Config file path: /Users/davec/.hermes/config.yaml
- Command exit code was 0

## Concepts
- Hermes config
- memory provider
- configuration management

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
