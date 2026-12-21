---
type: CommandRun
title: Hermes config set quick_commands.pu.command
description: Terminal command configuring a project quick command in Hermes
resource: agentmemory://observation/obs_mtd8rnjm_4d7346afe424
tags: ["Hermes CLI configuration", "quick commands", "shell command configuration", "commandrun"]
timestamp: 2026-08-28T17:44:45.296158+00:00
source: agentmemory
session_id: 20260828_122050_a979c1
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to configure Hermes by setting the quick_commands.pu.command configuration key. The value points to a Python projects script with the --no-cd flag, and the setting was successfully saved to the user's Hermes config YAML file.

## Facts
- Set quick_commands.pu.command using hermes config set
- Command value: python3 ~/.hermes/skills/productivity/projects/scripts/projects.py use --no-cd "$1"
- Configuration written to /Users/davec/.hermes/profiles/cc/config.yaml
- Exit code 0, no error reported

## Concepts
- Hermes CLI configuration
- quick commands
- shell command configuration

## Files
- `/Users/davec/.hermes/profiles/cc/config.yaml`

_Importance: 4 · Confidence: 1_
