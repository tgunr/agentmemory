---
type: Error
title: Hermes config file write refused
description: patch to /home/davec/.hermes/config.yaml blocked as security-sensitive
resource: agentmemory://observation/obs_mxyimm2r_d0943416068e
tags: ["Hermes config", "security-sensitive configuration protection", "CLI config commands", "error"]
timestamp: 2026-12-22T09:42:45.315571+00:00
source: agentmemory
session_id: local-e8c2a34ff470113602f35c0011b233e7f5a0aef8bbdace6c331f63a55a5e0192
importance: 4
confidence: 1
---
# Summary

The agent tried to patch Hermes configuration to enable an API server platform, but the operation was blocked because the config file is security-sensitive. The system requires using the hermes config CLI commands rather than direct file edits for such changes.

## Facts
- Tool patch attempted to edit /home/davec/.hermes/config.yaml
- Write refused: agent cannot modify security-sensitive configuration with file tools
- Use 'hermes config set <key> <value>' and 'hermes config get <key>' instead
- 'hermes config path' prints the config file location
- Intended change: add api_server platform (0.0.0.0:8642) alongside disabled telegram and discord
- Duration 22446 ms; status error

## Concepts
- Hermes config
- security-sensitive configuration protection
- CLI config commands

## Files
- `/home/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
