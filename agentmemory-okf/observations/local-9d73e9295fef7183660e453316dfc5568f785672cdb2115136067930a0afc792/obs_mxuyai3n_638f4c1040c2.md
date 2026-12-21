---
type: Error
title: Hermes config file write refused by security policy
description: Attempted patch to /home/davec/.hermes/config.yaml blocked
resource: agentmemory://observation/obs_mxuyai3n_638f4c1040c2
tags: ["Hermes config", "security-sensitive configuration", "configuration management", "error"]
timestamp: 2026-12-19T21:50:09.443706+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 5
confidence: 1
---
# Summary

A patch tool call was denied when attempting to modify /home/davec/.hermes/config.yaml. The system refused because Hermes configuration is classified as security-sensitive and cannot be edited via file tools. The agent must use the Hermes CLI config commands instead to change settings.

## Facts
- Tool name: patch, targeting /home/davec/.hermes/config.yaml
- Error: Refusing to write to Hermes config file; agent cannot modify security-sensitive configuration with file tools
- Required alternative: use 'hermes config set <key> <value>' and 'hermes config get <key>'
- Command 'hermes config path' prints the config file location
- Patch attempted to add 'osascript *' to a restricted list in the config

## Concepts
- Hermes config
- security-sensitive configuration
- configuration management

## Files
- `/home/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
