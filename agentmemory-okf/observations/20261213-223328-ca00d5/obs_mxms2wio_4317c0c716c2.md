---
type: CommandRun
title: List Hermes profiles and read model config
description: Terminal check of ~/.hermes/profiles and model defaults
resource: agentmemory://observation/obs_mxms2wio_4317c0c716c2
tags: ["Hermes profiles", "Hermes configuration", "model provider configuration", "gateway restart", "mixed sys.modules", "commandrun"]
timestamp: 2026-12-14T04:34:07.776444+00:00
source: agentmemory
session_id: 20261213_223328_ca00d5
importance: 3
confidence: 1
---
# Summary

The agent inspected the Hermes profile directories and queried the active model configuration. It confirmed the profile set and that the default model is subquadratic/subq-savant-1.4 served through the custom:kilocode provider. Both config queries surfaced a warning that gateways were not restarted after a previous `hermes update`, meaning running gateways may be using stale mixed sys.modules until a restart is performed.

## Facts
- Profiles directory contains: .deleted, ai, cc, default, designer, ollama, systems, worker
- ~/.hermes/config.yaml last modified Dec 13 22:30:01 2026
- model.default = subquadratic/subq-savant-1.4
- model.provider = custom:kilocode
- Warning emitted: a previous `hermes update` pulled new code but did not restart running gateways; gateways may still serve pre-update modules (mixed sys.modules); remedy is `hermes update` or `hermes gateway restart`
- Command exited with code 0 and no error

## Concepts
- Hermes profiles
- Hermes configuration
- model provider configuration
- gateway restart
- mixed sys.modules

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/`

_Importance: 3 · Confidence: 1_
