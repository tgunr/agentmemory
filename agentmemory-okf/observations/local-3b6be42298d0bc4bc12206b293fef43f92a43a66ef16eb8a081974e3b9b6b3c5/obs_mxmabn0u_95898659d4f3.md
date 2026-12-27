---
type: CommandRun
title: Inspect Hermes config tool lists for channels and plugins
description: Read ~/.hermes/config.yaml and profiles/designer/config.yaml to review enabled toolsets and known plugin toolsets
resource: agentmemory://observation/obs_mxmabn0u_95898659d4f3
tags: ["Hermes agent config", "toolset configuration", "plugin toolsets", "channel integrations", "commandrun"]
timestamp: 2026-12-13T20:17:02.286475+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 4
confidence: 1
---
# Summary

A terminal command inspected Hermes configuration to review which toolsets are enabled per channel and which plugins are known. The Discord/channel configuration is broad, while plugin toolsets include homeassistant and web-search-plus across several integrations. This helps understand agent capabilities and per-profile differences.

## Facts
- ~/.hermes/config.yaml shows a channel tool list containing video, video_gen, vision, web, x_search, yuanbao and a Discord list containing browser, clarify, code_execution, computer_use, connections, context_engine, cronjob, delegation, discord, discord_admin, file, image_gen, kanban, memory, session_search, skills, stt, terminal, todo, tts, video, video_gen, vision, web, x_search, yuanbao.
- known_plugin_toolsets in config.yaml maps acp to homeassistant, cli to a2a/elevenlabs_music/homeassistant/web-search-plus, google_chat to homeassistant, teams to homeassistant, telegram to a2a/homeassistant/web-search-plus, webhook to homeassistant, discord to a2a/homeassistant/web-search-plus.
- The same config has local_runtime.enabled set to false and an empty logging section.
- profiles/designer/config.yaml known_plugin_toolsets lists cli (a2a, homeassistant), telegram (homeassistant, spotify), google_chat (homeassistant), teams (homeassistant), acp (homeassistant), webhook (homeassistant).

## Concepts
- Hermes agent config
- toolset configuration
- plugin toolsets
- channel integrations

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/designer/config.yaml`

_Importance: 4 · Confidence: 1_
