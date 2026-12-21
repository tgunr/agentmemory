---
type: CommandRun
title: Inspected hermes config set help and config path
description: hermes CLI configuration command documentation lookup
resource: agentmemory://observation/obs_msalpi26_3e3e6bf3efe7
tags: ["CLI configuration", "hermes config", "command-line interface", "commandrun"]
timestamp: 2026-08-01T16:43:58.966684+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 3
confidence: 1
---
# Summary

The user ran a terminal command to inspect the hermes config set CLI help and retrieve the active configuration file path. The output shows the command accepts an optional key-value pair with a --force flag for unrecognized keys, and the configuration lives in the user's Hermes profile directory.

## Facts
- hermes config set usage: hermes config set [-h] [--force] [key] [value]
- Positional arguments: key (e.g., model, terminal.backend) and value
- --force flag skips unknown-key notice for keys the running version doesn't recognize; value is saved either way
- Config file path: /Users/davec/.hermes/profiles/ai/config.yaml
- Command completed with exit code 0

## Concepts
- CLI configuration
- hermes config
- command-line interface

## Files
- `/Users/davec/.hermes/profiles/ai/config.yaml`

_Importance: 3 · Confidence: 1_
