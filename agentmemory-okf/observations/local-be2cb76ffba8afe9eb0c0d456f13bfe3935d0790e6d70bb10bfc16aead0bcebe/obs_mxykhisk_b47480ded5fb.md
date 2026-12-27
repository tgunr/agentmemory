---
type: CommandRun
title: List Hermes profiles and locate projects config
description: Inspected ~/.hermes/profiles and config.yaml projects commands
resource: agentmemory://observation/obs_mxykhisk_b47480ded5fb
tags: ["Hermes profiles", "project commands", "config.yaml", "commandrun"]
timestamp: 2026-12-22T10:34:47.012282+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 4
confidence: 1
---
# Summary

A terminal command listed the available Hermes profiles and searched config.yaml for project-related aliases. It revealed four profiles and confirmed the project utility commands point to the projects.py script under hermes-knowledge.

## Facts
- Profiles found: ctc, default, free, systems
- Config defines project-detect, project-list, project-stats commands
- Project commands invoke /usr/bin/python3 ~/sources/hermes-knowledge/skills/productivity/projects/scripts/projects.py
- Config path inspected: /home/davec/.hermes/config.yaml

## Concepts
- Hermes profiles
- project commands
- config.yaml

## Files
- `/home/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
