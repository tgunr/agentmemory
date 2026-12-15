---
type: CommandRun
title: Update Hermes vision model configuration
description: Modifying ~/.hermes/config.yaml via terminal
resource: agentmemory://observation/obs_mwvcbcmm_26e42778f5c0
tags: ["configuration management", "vision model configuration", "Hermes config", "commandrun"]
timestamp: 2026-11-24T23:43:01.294697+00:00
source: agentmemory
session_id: local-638319a7382e5e4a566f453e02bf79b3893216664ef98f81f6b393ea4238ea76
importance: 6
confidence: 1
---
# Summary

The user updated the Hermes vision model settings to use Claude Opus 5.5. This involved creating a backup of the configuration file and using a Python script to perform a precise string replacement of the vision block.

## Facts
- Backed up config.yaml to config.yaml.bak-vision
- Changed vision model from 'kilo-auto/efficient' to 'anthropic/claude-opus-5.5'
- Updated configuration using a Python inline script and sed verification

## Concepts
- configuration management
- vision model configuration
- Hermes config

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/config.yaml.bak-vision`

_Importance: 6 · Confidence: 1_
