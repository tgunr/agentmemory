---
type: CommandRun
title: Verify turboquant8 config across hermes profiles and check service health
description: Terminal check on default, ollama, develop profiles plus cache, disk, and port 8008
resource: agentmemory://observation/obs_mt9u8tgq_ea631040da8c
tags: ["hermes profiles", "YAML provider configuration", "quick commands registration", "service health check", "commandrun"]
timestamp: 2026-08-26T08:34:53.352144+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 5
confidence: 1
---
# Summary

A shell loop verified that turboquant8 is registered as a provider and tq08/tq08-stop are registered as quick commands in all three hermes profiles. It also confirmed the huggingface model cache is 8.5G, the disk is 93% full, and the local inference service on port 8008 is healthy (HTTP 200). This is a status verification, not a configuration change.

## Facts
- All three hermes profiles (default, ollama, develop) have turboquant8=True provider, tq08=True quick command, and tq08-stop=True quick command
- Huggingface cache size is 8.5G at /Users/davec/.cache/huggingface/hub
- Disk /System/Volumes/Data is 93% full (127Gi free of 1.8Ti)
- Service on port 8008 is up and responding with HTTP 200 at /v1/models
- Config files checked: /Users/davec/.hermes/profiles/{default,ollama,develop}/config.yaml

## Concepts
- hermes profiles
- YAML provider configuration
- quick commands registration
- service health check

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`

_Importance: 5 · Confidence: 1_
