---
type: CommandRun
title: Inspect Hermes platform configurations across profiles
description: Terminal command listing enabled platforms in ~/.hermes config files
resource: agentmemory://observation/obs_mxma7yhs_64db4618bb37
tags: ["YAML configuration", "platform configuration", "Hermes profiles", "commandrun"]
timestamp: 2026-12-13T20:14:10.528899+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 3
confidence: 1
---
# Summary

A terminal command inspected platform sections across Hermes configuration files in ~/.hermes. The main config enables Telegram, while most profiles either disable email or lack a platforms section entirely. The worker profile explicitly disables both email and Telegram.

## Facts
- Command executed from ~/.hermes directory, exit code 0, duration 127ms
- config.yaml has platforms.telegram.enabled: true
- profiles/ai/config.yaml has platforms.email.enabled: false
- profiles/cc/config.yaml has platforms.email.enabled: false
- profiles/default/config.yaml has no platforms section
- profiles/designer/config.yaml has no platforms section
- profiles/ollama/config.yaml has platforms.email.enabled: false
- profiles/systems/config.yaml has platforms.email.enabled: false
- profiles/worker/config.yaml has platforms.email.enabled: false and platforms.telegram.enabled: false
- Task ID: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5

## Concepts
- YAML configuration
- platform configuration
- Hermes profiles

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/designer/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`
- `~/.hermes/profiles/worker/config.yaml`

_Importance: 3 · Confidence: 1_
