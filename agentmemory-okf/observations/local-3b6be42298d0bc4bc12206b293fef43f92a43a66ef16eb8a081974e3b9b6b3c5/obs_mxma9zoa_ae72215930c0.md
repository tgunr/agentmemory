---
type: CommandRun
title: Check ruamel.yaml availability and count comments in hermes configs
description: Inspected installed ruamel.yaml and comment counts across hermes profile configs
resource: agentmemory://observation/obs_mxma9zoa_ae72215930c0
tags: ["ruamel.yaml", "hermes config", "YAML comments", "commandrun"]
timestamp: 2026-12-13T20:15:45.370236+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 3
confidence: 1
---
# Summary

Ran a quick check confirming ruamel.yaml 0.18.16 is available and counted leading-comment lines in the main hermes config and each profile config. Several profiles (ai, cc, ollama, systems, worker) contain comments while the main, default, and designer configs do not.

## Facts
- ruamel.yaml 0.18.16 is installed
- ~/.hermes/config.yaml has 0 comment lines
- ~/.hermes/profiles/ai/config.yaml has 1 comment line
- ~/.hermes/profiles/cc/config.yaml has 1 comment line
- ~/.hermes/profiles/default/config.yaml has 0 comment lines
- ~/.hermes/profiles/designer/config.yaml has 0 comment lines
- ~/.hermes/profiles/ollama/config.yaml has 1 comment line
- ~/.hermes/profiles/systems/config.yaml has 1 comment line
- ~/.hermes/profiles/worker/config.yaml has 2 comment lines

## Concepts
- ruamel.yaml
- hermes config
- YAML comments

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/designer/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`
- `~/.hermes/profiles/worker/config.yaml`

_Importance: 3 · Confidence: 1_
