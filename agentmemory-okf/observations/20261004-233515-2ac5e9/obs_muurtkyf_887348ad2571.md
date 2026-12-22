---
type: CommandRun
title: Inspected Hermes profile plugin configs
description: Ran terminal loop over designer, worker, default, cc profiles in ~/.hermes
resource: agentmemory://observation/obs_muurtkyf_887348ad2571
tags: ["Hermes profiles", "plugin configuration", "YAML config", "AI provider plugins", "commandrun"]
timestamp: 2026-10-05T04:49:55.284473+00:00
source: agentmemory
session_id: 20261004_233515_2ac5e9
importance: 4
confidence: 1
---
# Summary

A Python snippet extracted crude plugins blocks from four Hermes profile config.yaml files. The inspection revealed that designer and cc have extensive disabled plugin lists, default enables only agentmemory_observer, and worker has no plugins configuration at all, indicating divergent plugin enablement across profiles.

## Facts
- designer config.yaml has a plugins.disabled block listing providers including alibaba-coding-plan-provider, alibaba-provider, anthropic-provider, arcee-provider, azure-foundry-provider, bedrock-provider, browser-browserbase, browser-firecrawl, copilot-acp-provider, copilot-provider, deepseek-provider, discord-platform, gemini-provider, gmi-provider, google_chat-platform, google_meet, homeassistant-platform, huggingface-provider, image_gen/comfyui, irc-platform, kimi-coding-provider, krea, langfuse, line-platform, mattermost-platform, minimax-provider, nemo_relay, nous-provider, novita-provider, ntfy
- worker config.yaml has no plugins block
- default config.yaml has plugins.enabled containing only agentmemory_observer
- cc config.yaml has a plugins.disabled block with additional entries including basic, browser-browser-use, disk-cleanup, fal, nou (output truncated)
- Command exited with code 0 and no error

## Concepts
- Hermes profiles
- plugin configuration
- YAML config
- AI provider plugins

## Files
- `~/.hermes/profiles/designer/config.yaml`
- `~/.hermes/profiles/worker/config.yaml`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`

_Importance: 4 · Confidence: 1_
