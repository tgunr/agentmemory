---
type: CommandRun
title: Audit BlueBubbles configurations
description: Searching for BlueBubbles environment variables and config settings
resource: agentmemory://observation/obs_mtbl6qyf_85947e2663ae
tags: ["environment variables", "configuration management", "BlueBubbles", "commandrun"]
timestamp: 2026-08-27T13:56:52.596546+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 4
confidence: 1
---
# Summary

The user performed a grep audit across all Hermes profile .env files and the main config.yaml to map out BlueBubbles integration settings. This confirms that while environment variables exist across several profiles, the feature is globally disabled in the main configuration.

## Facts
- BlueBubbles configurations are spread across multiple .env files: global, ai, develop, and systems profiles.
- Global .env uses localhost for BLUEBUBBLES_SERVER_URL, while ai/develop use 192.168.88.7, and systems uses 10.1.2.7.
- In /Users/davec/.hermes/config.yaml, the bluebubbles feature is explicitly set to enabled: false at line 1136.
- The systems profile contains a specific BLUEBUBBLES_HOME_CHANNEL set to +193****0811.

## Concepts
- environment variables
- configuration management
- BlueBubbles

## Files
- `/Users/davec/.hermes/.env`
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/ai/.env`
- `/Users/davec/.hermes/profiles/develop/.env`
- `/Users/davec/.hermes/profiles/systems/.env`

_Importance: 4 · Confidence: 1_
