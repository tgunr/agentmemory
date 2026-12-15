---
type: CommandRun
title: Inspect Hermes profile working directories
description: Searching ~/.hermes configuration files for 'cwd' settings
resource: agentmemory://observation/obs_mxnsja55_69bff74faf03
tags: ["configuration management", "Hermes profiles", "working directory (cwd)", "commandrun"]
timestamp: 2026-12-14T21:34:38.105181+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 3
confidence: 1
---
# Summary

The user executed a shell command to audit the working directory (cwd) configurations across multiple Hermes profiles. This helps identify the base directory context for different user roles or system environments.

## Facts
- The command searched ~/.hermes/config.yaml and all subdirectory config.yaml files for 'cwd' or 'terminal.cwd' definitions.
- Found profile config files at: ~/.hermes/profiles/cc/config.yaml, ~/.hermes/profiles/default/config.yaml, ~/.hermes/profiles/designer/config.yaml, ~/.hermes/profiles/free/config.yaml, and ~/.hermes/profiles/systems/config.yaml.
- The grep command execution returned list of profile files but did not output specific line contents for 'cwd' in this truncated view.

## Concepts
- configuration management
- Hermes profiles
- working directory (cwd)

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/designer/config.yaml`
- `~/.hermes/profiles/free/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`

_Importance: 3 · Confidence: 1_
