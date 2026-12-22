---
type: Error
title: Hermes config edit refused for security reasons
description: Patch attempt on ~/.hermes/config.yaml blocked
resource: agentmemory://observation/obs_munz6xev_ddeed41ea469
tags: ["Hermes config", "security-sensitive configuration", "shell_init_files", "error"]
timestamp: 2026-09-30T10:41:52.035968+00:00
source: agentmemory
session_id: 20260930_053127_999441
importance: 5
confidence: 1
---
# Summary

An attempt to patch the Hermes configuration file was blocked because the system treats ~/.hermes/config.yaml as security-sensitive. The agent is prohibited from modifying it directly and must use the `hermes config` command or manual editing instead.

## Facts
- Target file: /Users/davec/.hermes/config.yaml
- Attempted change: shell_init_files from single-quoted to double-quoted YAML syntax
- Error: Refusing to write to Hermes config file - agent cannot modify security-sensitive configuration
- Suggested alternative: edit ~/.hermes/config.yaml directly or use 'hermes config' CLI

## Concepts
- Hermes config
- security-sensitive configuration
- shell_init_files

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
