---
type: CommandRun
title: Inspect Hermes config for calendar/location/weather/timezone settings
description: Search across main and default profile configs
resource: agentmemory://observation/obs_my0qlqcq_430ce801f3dd
tags: ["Hermes config", "timezone configuration", "Google integrations", "commandrun"]
timestamp: 2026-12-23T23:01:33.482354+00:00
source: agentmemory
session_id: local-9992e7f36d2d56d37c8b4614cd9ab05ad6a4b1d16538918b6501cc6592746d9a
importance: 3
confidence: 1
---
# Summary

A grep across the main and default-profile Hermes configs found only Google-related integrations and an empty timezone field; no calendar, location, city, or weather configuration is present. This indicates the agent's location/timezone context is currently unset.

## Facts
- timezone field at line 1174 of ~/.hermes/config.yaml is empty ('')
- Config references google_chat (line 429), google_chat-platform and google_meet (lines 806-807), and google entries (lines 851, 1261)
- Google Chrome executable path at line 144: /Applications/Google Chrome.app/Contents/MacOS/Google Chrome
- No direct calendar/location/city/weather hits besides google mentions
- Default profile directory exists at ~/.hermes/profiles/default/ with config.yaml and several backups

## Concepts
- Hermes config
- timezone configuration
- Google integrations

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/default/config.yaml`

_Importance: 3 · Confidence: 1_
