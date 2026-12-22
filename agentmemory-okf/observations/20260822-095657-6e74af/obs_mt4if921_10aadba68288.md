---
type: CommandRun
title: Inspected Hermes skills config in develop and default profiles
description: Terminal grep of skills and external_dirs settings in YAML configs
resource: agentmemory://observation/obs_mt4if921_10aadba68288
tags: ["Hermes configuration", "skills configuration", "external_dirs", "YAML config", "commandrun"]
timestamp: 2026-08-22T15:05:07.222974+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 4
confidence: 1
---
# Summary

A terminal command searched both the develop profile and default Hermes configuration for skills and external_dirs settings. The develop profile uses an absolute path /Users/davec/sources/hermes-knowledge/skills while the default uses ~/sources/hermes-knowledge/skills, with all other skill-related settings matching between the two files.

## Facts
- Develop profile ~/.hermes/profiles/develop/config.yaml line 480 has skills: block with external_dirs at line 481 pointing to /Users/davec/sources/hermes-knowledge/skills
- Default ~/.hermes/config.yaml line 533 has skills: block with external_dirs at line 534 pointing to ~/sources/hermes-knowledge/skills
- Both configs share identical template_vars, inline_shell, inline_shell_timeout, guard_agent_created, write_approval, and creation_nudge_interval settings
- Command exited with code 0 and no errors

## Concepts
- Hermes configuration
- skills configuration
- external_dirs
- YAML config

## Files
- `~/.hermes/profiles/develop/config.yaml`
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
