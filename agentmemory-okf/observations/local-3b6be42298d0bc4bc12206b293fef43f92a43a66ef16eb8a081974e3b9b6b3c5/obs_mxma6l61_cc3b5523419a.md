---
type: discovery
title: Inspected Hermes agent profile config files
description: Terminal command compared tools and integrations across default, designer, and cc profiles
resource: agentmemory://observation/obs_mxma6l61_cc3b5523419a
tags: ["Hermes AI agent configuration", "Profile-based tool configuration", "YAML config files", "discovery"]
timestamp: 2026-12-13T20:13:06.601897+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 3
confidence: 1
---
# Summary

A terminal command listed and inspected Hermes YAML configuration files across the default, designer, and cc profiles to compare enabled tools and messaging integrations. The output reveals profile-specific capability differences: designer adds video/video_gen, cc adds messaging and hermes-google_chat/hermes-teams, while default includes web-search-plus and x_search. This documents how Hermes profiles differentiate agent capabilities through config-driven tool and integration lists.

## Facts
- Command exited 0 with no error; output shows ~/.hermes/profiles/default/config.yaml is -rw-------@, 10060 bytes, owned by davec:staff, modified Oct 31 10:31
- Default profile tools: image_gen, kanban, memory, session_search, skills, terminal, todo, tts, vision, web, web-search-plus, x_search; integrations include homeassistant, qqbot, signal, slack, telegram
- Designer profile tools: delegation, file, image_gen, kanban, memory, session_search, skills, terminal, todo, tts, video, video_gen, vision, web, x_search; integrations include discord, hermes-discord, hermes-google_chat absent
- CC profile tools: memory, messaging, session_search, skills, terminal, todo, tts, vision, web; integrations include discord/hermes-discord, google_chat/hermes-google_chat, teams/hermes-teams

## Concepts
- Hermes AI agent configuration
- Profile-based tool configuration
- YAML config files

## Files
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/designer/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`

_Importance: 3 · Confidence: 1_
