---
type: discovery
title: Explore Hermes configuration and profiles
description: Scanning .hermes directory for configuration files and active profiles
resource: agentmemory://observation/obs_mufnizuu_967650d86a93
tags: ["configuration management", "profile-based configuration", "Hermes agent", "discovery"]
timestamp: 2026-09-24T14:53:10.273201+00:00
source: agentmemory
session_id: 20260924_094430_4009bb
importance: 4
confidence: 1
---
# Summary

The user executed a search within the .hermes directory to understand the configuration structure. Discovered a profile-based architecture where different environments (e.g., ollama, develop, systems) have their own configuration settings.

## Facts
- Main configuration is located at /Users/davec/.hermes/config.yaml
- Multiple profiles exist in /Users/davec/.hermes/profiles: ai, cc, default, develop, ollama, personal, ranch, shop, systems
- Profiles contain individual config.yaml files

## Concepts
- configuration management
- profile-based configuration
- Hermes agent

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/ai/config.yaml`
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/.hermes/profiles/personal/config.yaml`
- `/Users/davec/.hermes/profiles/ranch/config.yaml`
- `/Users/davec/.hermes/profiles/shop/config.yaml`
- `/Users/davec/.hermes/profiles/systems/config.yaml`

_Importance: 4 · Confidence: 1_
