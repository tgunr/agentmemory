---
type: CommandRun
title: Configure Hermes quick command 'pu'
description: Setting up a productivity project selector command
resource: agentmemory://observation/obs_mtd8gmsh_189343af447c
tags: ["CLI configuration", "quick commands", "productivity automation", "hermes config", "commandrun"]
timestamp: 2026-08-28T17:36:11.102354+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 5
confidence: 1
---
# Summary

The user configured a custom quick command named 'pu' within the Hermes configuration. This command executes a specific Python script to manage productivity projects, allowing for rapid project switching via the agent.

## Facts
- Command 'pu' type set to 'exec'
- Command 'pu' execution string: python3 ~/.hermes/skills/productivity/projects/scripts/projects.py use "$1"
- Configuration updated in /Users/davec/.hermes/profiles/cc/config.yaml

## Concepts
- CLI configuration
- quick commands
- productivity automation
- hermes config

## Files
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `~/.hermes/skills/productivity/projects/scripts/projects.py`

_Importance: 5 · Confidence: 1_
