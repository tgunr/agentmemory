---
type: CommandRun
title: Explore hermes config CLI
description: Checking available configuration management commands
resource: agentmemory://observation/obs_mu9j9boq_e3531a51d4eb
tags: ["CLI configuration management", "Hermes Agent", "process management", "commandrun"]
timestamp: 2026-09-20T08:07:03.527418+00:00
source: agentmemory
session_id: 20260920_030430_a1574b
importance: 2
confidence: 0.9
---
# Summary

The user executed 'hermes config --help' to understand how to manage agent configuration. The output reveals various ways to inspect and modify configuration settings and warns of a pending manual restart for a running service.

## Facts
- hermes config supports subcommands: show, edit, get, set, unset, path, env-path, check, migrate
- A warning indicates a running hermes serve process (pid 85032) may be serving pre-update code

## Concepts
- CLI configuration management
- Hermes Agent
- process management

_Importance: 2 · Confidence: 0.9_
