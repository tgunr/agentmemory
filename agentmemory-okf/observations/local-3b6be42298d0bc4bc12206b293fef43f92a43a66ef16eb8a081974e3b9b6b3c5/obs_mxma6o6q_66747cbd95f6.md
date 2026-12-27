---
type: CommandRun
title: Searched Hermes config files for chat platform settings
description: Ran grep for discord/google_chat/teams across config.yaml and profile configs
resource: agentmemory://observation/obs_mxma6o6q_66747cbd95f6
tags: ["Hermes chat platform integration", "discord", "google_chat", "teams", "YAML configuration", "commandrun"]
timestamp: 2026-12-13T20:13:10.514134+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 4
confidence: 1
---
# Summary

A terminal command searched multiple Hermes YAML configuration files for discord, google_chat, and teams settings to inventory chat platform configuration. The output revealed top-level discord connection settings, per-platform streaming flags, tool category mappings, and hermes-* integration package references across the main config and cc/designer profiles. No changes were made; this was a read-only discovery of existing chat platform configuration.

## Facts
- Command executed in ~/.hermes with duration 92ms, status ok, no error
- Searched config.yaml, profiles/cc/config.yaml, profiles/designer/config.yaml, profiles/ollama/config.yaml, profiles/systems/config.yaml
- config.yaml line 234 defines discord settings: allow_any_attachment false, auto_thread true, history_backfill true, empty allowed_channels/dm_role_auth_guild/free_response_channels
- Discord platform streaming disabled at config.yaml line 287; telegram streaming enabled at line 290
- google_chat and teams appear as tool categories mapping to homeassistant (config.yaml lines 446-449)
- hermes-discord, hermes-google_chat, hermes-teams listed as integration packages in cc config (lines 1015-1027)
- Discord streaming disabled in cc profile (line 374) and designer profile (line 447); telegram streaming enabled in both
- designer profile maps google_chat and teams to homeassistant (lines 915-918)

## Concepts
- Hermes chat platform integration
- discord
- google_chat
- teams
- YAML configuration

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/designer/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`

_Importance: 4 · Confidence: 1_
