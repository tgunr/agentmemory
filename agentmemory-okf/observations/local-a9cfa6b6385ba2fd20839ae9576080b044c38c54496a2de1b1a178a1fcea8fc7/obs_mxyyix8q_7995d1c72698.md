---
type: CommandRun
title: Explored Hermes skills directories and Plex-related files
description: Terminal command listing ~/.hermes skills and searching for plex artifacts
resource: agentmemory://observation/obs_mxyyix8q_7995d1c72698
tags: ["Hermes skills directory structure", "Plex integration", "プラグインカタログ", "commandrun"]
timestamp: 2026-12-22T17:07:47.018846+00:00
source: agentmemory
session_id: local-a9cfa6b6385ba2fd20839ae9576080b044c38c54496a2de1b1a178a1fcea8fc7
importance: 5
confidence: 1
---
# Summary

An exploration command mapped the Hermes skills directory layout and located Plex integration artifacts. This reveals the agent's skill organization across multiple profiles and identifies Plex-related scripts and plugin catalog entries relevant to media integration.

## Facts
- Command ran: ls ~/.hermes/skills, ls ~/.hermes/shared-skills, find ~/.hermes -maxdepth 4 -iname "*plex*", find skills directories
- Exit code 0, duration 739ms, no error
- Top-level skills include: agent-memory-infrastructure, api-key-testing, apple, apple-docs, autonomous-ai-agents, cnc-cam, devops, github, health, mcp, media, research, self-hosted-services, slicer-automation, and more
- Shared skills include: autonomous-ai-agents, cnc-cam, creative, productivity, rare, research
- Plex-related files found: /home/davec/.hermes/scripts/plex-support-watch.py, plugin-catalog/hermes-plexus.yaml, plugin-catalog/hermes-plex-music.yaml
- Multiple skills directories exist under hermes-agent, hermes-agent-self-evolution, profiles/default, profiles/systems, and profiles/ctc plugins

## Concepts
- Hermes skills directory structure
- Plex integration
- プラグインカタログ

## Files
- `/home/davec/.hermes/scripts/plex-support-watch.py`
- `/home/davec/.hermes/hermes-agent/plugin-catalog/hermes-plexus.yaml`
- `/home/davec/.hermes/hermes-agent/plugin-catalog/hermes-plex-music.yaml`

_Importance: 5 · Confidence: 1_
