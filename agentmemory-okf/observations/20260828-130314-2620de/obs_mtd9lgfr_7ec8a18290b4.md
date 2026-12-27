---
type: FileRead
title: Read Hermes profile config.yaml task definitions
description: Lines 630-649 of /Users/davec/.hermes/profiles/cc/config.yaml (1035 total lines)
resource: agentmemory://observation/obs_mtd9lgfr_7ec8a18290b4
tags: ["Hermes profile configuration", "exec task definitions", "shell command aliases", "security settings", "fileread"]
timestamp: 2026-08-28T18:07:55.765026+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 3
confidence: 1
---
# Summary

Read a section of the Hermes profile configuration showing TurboQuant MLX workload switcher aliases and a project navigation task, along with security flags. The file is much larger than the displayed window and requires offset=650 to continue.

## Facts
- Read lines 630-649 of config.yaml; file is 1035 lines total, 24133 bytes, truncated output
- Defines exec tasks tq08/tq14/tq27/tq-stop calling bash tq_switch.sh with args 8/14/27/stop
- Defines exec task pu calling python3 ~/.hermes/skills/productivity/projects/scripts/projects.py use --no-cd "$1"
- hooks_auto_accept: false
- security settings: allow_private_urls: true, redact_secrets: false
- Hint suggests continuing read at offset=650

## Concepts
- Hermes profile configuration
- exec task definitions
- shell command aliases
- security settings

## Files
- `/Users/davec/.hermes/profiles/cc/config.yaml`

_Importance: 3 · Confidence: 1_
