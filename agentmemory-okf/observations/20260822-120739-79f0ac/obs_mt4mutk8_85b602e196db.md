---
type: CommandRun
title: Inspect quick_commands in Hermes YAML configs
description: Checked top-level keys following quick_commands across Hermes config and profile files
resource: agentmemory://observation/obs_mt4mutk8_85b602e196db
tags: ["YAML configuration", "quick_commands", "Hermes profiles", "commandrun"]
timestamp: 2026-08-22T17:09:12.100047+00:00
source: agentmemory
session_id: 20260822_120739_79f0ac
importance: 3
confidence: 1
---
# Summary

The command scanned four Hermes YAML configuration files to locate quick_commands sections and identify the next top-level key. This establishes where quick_commands sits relative to hooks_auto_accept in most profiles and shows the AI profile has onboarding next instead.

## Facts
- In ~/.hermes/config.yaml, quick_commands is at line 649 and the next top-level key is hooks_auto_accept: false at line 682.
- In ~/.hermes/profiles/develop/config.yaml, quick_commands is at line 597 and the next top-level key is hooks_auto_accept: false at line 635.
- In ~/.hermes/profiles/cc/config.yaml, quick_commands is at line 585 and the next top-level key is hooks_auto_accept: false at line 623.
- In ~/.hermes/profiles/ai/config.yaml, quick_commands is at line 172 and the next top-level key is onboarding at line 200.
- The terminal command exited with code 0.

## Concepts
- YAML configuration
- quick_commands
- Hermes profiles

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/develop/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/ai/config.yaml`

_Importance: 3 · Confidence: 1_
