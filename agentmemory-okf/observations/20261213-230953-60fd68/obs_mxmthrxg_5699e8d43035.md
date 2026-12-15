---
type: CommandRun
title: Inspect Hermes profiles configuration
description: Executing shell script to parse profile.yaml files
resource: agentmemory://observation/obs_mxmthrxg_5699e8d43035
tags: ["YAML configuration", "profile management", "Hermes profiles", "commandrun"]
timestamp: 2026-12-14T05:13:41.284181+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 4
confidence: 1
---
# Summary

Ran a loop-based command to extract metadata from YAML profiles in the ~/.hermes directory. The results show that several profiles exist but are currently unconfigured or contain empty fields.

## Facts
- Searched profiles directory in ~/.hermes for specific profiles: ai, cc, default, designer, ollama, systems, worker
- Detected active profiles: designer, ollama, worker
- All detected profiles (designer, ollama, worker) currently have None/null values for name, gateway, model, and sectionId

## Concepts
- YAML configuration
- profile management
- Hermes profiles

## Files
- `~/.hermes/profiles/designer/profile.yaml`
- `~/.hermes/profiles/ollama/profile.yaml`
- `~/.hermes/profiles/worker/profile.yaml`

_Importance: 4 · Confidence: 1_
