---
type: CommandRun
title: Inspected Hermes YAML config profiles
description: Ranges of config.yaml and profile configs (cc, designer, ai, systems) under ~/.hermes
resource: agentmemory://observation/obs_mxma7el2_8df5e1f4b772
tags: ["YAML configuration", "platform settings", "plugin management", "Hermes config profiles", "commandrun"]
timestamp: 2026-12-13T20:13:44.726398+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 4
confidence: 1
---
# Summary

A terminal command inspected multiple Hermes configuration YAML files to gather platform enablement, installed/disabled plugins, browser path, voice mode, and telemetry settings. The output confirms email is disabled across several profiles, Telegram is enabled in cc, and the ai profile has Chrome and chained voice mode configured with telemetry off. This matters for understanding the current Hermes runtime configuration and which providers are available.

## Facts
- Command exited 0 with no error; viewed lines 805-830 of config.yaml, 1064-1085 of cc config, 421-445 of ai config, 1195-1215 of systems config, and platforms section of designer config
- Telegram platform enabled: true in cc profile; email platform enabled: false in cc, ai, and systems profiles
- Disabled plugins include alibaba-coding-plan-provider, anthropic-provider, deepseek-provider, gemini-provider, copilot-provider, and others
- Default installed plugins across profiles: google, hermes-mobile-app-connector, qqbot, weixin
- Ai profile sets browser executable_path to /Applications/Google Chrome.app/Contents/MacOS/Google Chrome, voice_chat_mode to chained, and telemetry shared_metrics disabled
- Designer profile platforms section returned empty

## Concepts
- YAML configuration
- platform settings
- plugin management
- Hermes config profiles

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/designer/config.yaml`
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`

_Importance: 4 · Confidence: 1_
