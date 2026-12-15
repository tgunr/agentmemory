---
type: CommandRun
title: Enable Anthropic and OpenAI providers in Hermes config
description: Automated YAML configuration update via Python script
resource: agentmemory://observation/obs_mxnqbqwg_fc415479d542
tags: ["YAML configuration", "plugin management", "provider fallback", "commandrun"]
timestamp: 2026-12-14T20:32:47.344384+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 6
confidence: 1
---
# Summary

A Python script was executed to programmatically update Hermes configuration files. The update enables Anthropic and OpenAI providers and adds them to the fallback provider rotation for both global and free profile settings.

## Facts
- Modified /Users/davec/.hermes/config.yaml
- Modified /Users/davec/.hermes/profiles/free/config.yaml
- Moved 'anthropic-provider' and 'openai-provider' from disabled to enabled plugins
- Added 'anthropic' and 'openai' to fallback_providers list

## Concepts
- YAML configuration
- plugin management
- provider fallback

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/free/config.yaml`

_Importance: 6 · Confidence: 1_
