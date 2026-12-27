---
type: CommandRun
title: Searched messaging platform config sections
description: Checked Discord, Google Chat, and Teams entries in Hermes YAML configs
resource: agentmemory://observation/obs_mxmabjwe_1db69b30b9f8
tags: ["YAML configuration", "messaging platform integrations", "Discord", "Google Chat", "Microsoft Teams", "commandrun"]
timestamp: 2026-12-13T20:16:58.238507+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 2
confidence: 1
---
# Summary

A grep across the Hermes configuration files located Discord, Google Chat, and Teams sections in the root config, while the designer profile only had Google Chat and Teams entries. This helps identify where messaging platform settings are defined and which profiles lack a Discord section.

## Facts
- Root config.yaml has discord at line 384, google_chat at 419, teams at 421, and discord again at 429.
- profiles/designer/config.yaml has google_chat at line 915 and teams at line 917.
- No discord line was reported for profiles/designer/config.yaml.
- The grep command exited successfully with code 0.

## Concepts
- YAML configuration
- messaging platform integrations
- Discord
- Google Chat
- Microsoft Teams

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/designer/config.yaml`

_Importance: 2 · Confidence: 1_
