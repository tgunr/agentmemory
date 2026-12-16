---
type: CommandRun
title: Investigate BlueBubbles configuration and environment variables
description: Searching for BlueBubbles settings across Hermes profiles and .env files
resource: agentmemory://observation/obs_mtbl5cfv_6c598ae74723
tags: ["environment variables", "BlueBubbles", "YAML configuration", "Hermes profiles", "webhook configuration", "commandrun"]
timestamp: 2026-08-27T13:55:47.128261+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 5
confidence: 1
---
# Summary

The command scanned the system for BlueBubbles related environment variables and configuration settings. It identified that while the main .env file has functional BlueBubbles settings, most profile-specific config.yaml files have empty server URLs, and the shell environment itself lacks these variables.

## Facts
- BlueBubbles is NOT set in the current shell environment.
- BlueBubbles configuration is present in /Users/davec/.hermes/.env
- BLUEBUBBLES_SERVER_URL is set to http://localhost:1234 in the main .env file.
- BLUEBUBBLES_WEBHOOK_HOST is set to 192.168.88.7.
- Multiple Hermes profiles (cc, develop, ollama, personal, ranch, shop, systems) have bluebubbles: entries in their config.yaml, but server_url is empty.
- .env files containing bluebubbles keys were found in .hermes/ and several profile directories.

## Concepts
- environment variables
- BlueBubbles
- YAML configuration
- Hermes profiles
- webhook configuration

## Files
- `/Users/davec/.hermes/.env`
- `/Users/davec/.hermes/profiles/ai/.env`
- `/Users/davec/.hermes/profiles/cc/.env`
- `/Users/davec/.hermes/profiles/develop/.env`
- `/Users/davec/.hermes/profiles/ollama/.env`
- `/Users/davec/.hermes/profiles/ranch/.env`
- `/Users/davec/.hermes/profiles/shop/.env`
- `/Users/davec/.hermes/profiles/systems/.env`
- `/Users/davec/.hermes/profiles/ai/config.yaml`
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/.hermes/profiles/personal/config.yaml`
- `/Users/davec/.hermes/profiles/ranch/config.yaml`
- `/Users/davec/.hermes/profiles/shop/config.yaml`
- `/Users/davec/.hermes/profiles/systems/config.yaml`

_Importance: 5 · Confidence: 1_
