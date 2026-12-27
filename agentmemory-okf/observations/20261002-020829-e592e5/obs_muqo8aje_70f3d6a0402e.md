---
type: CommandRun
title: Debug Hermes config set failure and profile resolution
description: Terminal command run in ~/.hermes
resource: agentmemory://observation/obs_muqo8aje_70f3d6a0402e
tags: ["Hermes CLI", "config profile", "configuration management", "commandrun"]
timestamp: 2026-10-02T07:58:18.456115+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 4
confidence: 1
---
# Summary

The user diagnosed a failed Hermes config set command by running it in ~/.hermes and inspecting profile behavior. The set command emitted usage examples rather than succeeding, pointing to a syntax or key-recognition issue. Both the -p default profile and root config report model.provider as kilocode, showing the default profile matches root behavior.

## Facts
- `hermes -p default config set "providers.kilocode.default_model=kilo-auto/free"` printed usage examples instead of applying the change, indicating invalid syntax or an unrecognized key
- Hermes config file path is /Users/davec/.hermes/config.yaml
- `hermes -p default config get model.provider` returns kilocode
- `hermes config get model.provider` (root, no profile) also returns kilocode
- The -p default profile resolves identically to root config for model.provider

## Concepts
- Hermes CLI
- config profile
- configuration management

## Files
- `/Users/davec/.hermes/config.yaml`
- `~/.hermes`

_Importance: 4 · Confidence: 1_
