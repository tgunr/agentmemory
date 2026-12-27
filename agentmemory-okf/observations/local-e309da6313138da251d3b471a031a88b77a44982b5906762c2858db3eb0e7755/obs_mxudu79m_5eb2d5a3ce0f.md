---
type: Error
title: Hermes config patch blocked by security policy
description: Attempted to modify /home/davec/.hermes/config.yaml via patch tool
resource: agentmemory://observation/obs_mxudu79m_5eb2d5a3ce0f
tags: ["configuration management", "security-sensitive config", "Hermes CLI", "hermes config set", "error"]
timestamp: 2026-12-19T12:17:36.586339+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 5
confidence: 1
---
# Summary

The agent attempted to patch the Hermes configuration file to increase max_spawn from 2 to 4 workers, but the operation was rejected because the config file is classified as security-sensitive. The system enforces that such settings must be changed through the 'hermes config set' CLI rather than direct file edits, and directed the user to use 'hermes config get' and 'hermes config path' instead.

## Facts
- Tool: patch, path: /home/davec/.hermes/config.yaml
- Change attempted: max_spawn from 2 to 4 parallel workers
- Error: Refusing to write to Hermes config file; security-sensitive configuration cannot be modified with file tools
- Recommended alternative: use 'hermes config set <key> <value>' CLI command
- Task ID: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
- Duration: 42734 ms

## Concepts
- configuration management
- security-sensitive config
- Hermes CLI
- hermes config set

## Files
- `/home/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
