---
type: discovery
title: Real notes directory and OKF indexing pipeline located
description: Explored ~/.startup/basic-memory/ plus nightly OKF index and mirror scripts
resource: agentmemory://observation/obs_mtg0d8ph_572cec62bbd1
tags: ["OKF bundle", "AgentMemory indexing", "Obsidian vault", "discovery"]
timestamp: 2026-08-30T16:12:54.481812+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 4
confidence: 1
---
# Summary

Inspected the actual notes vault location and the two OKF-related cron scripts. The nightly pipeline consolidates Kilo and Hermes conversations into a bundle and pushes only changed entries into AgentMemory; the mirror script separately snapshots Hermes sessions as markdown.

## Facts
- Real notes live at ~/.startup/basic-memory/ (Obsidian vault with subdirs: buildbotics, config, containers, G-code, gcode, ideas, MCP, networking, notes, project-notes, project-overview, project-updates, projects, prompts, reference)
- nightly_okf_index.sh rebuilds unified OKF bundle (Kilo + Hermes) via consolidate_conversations.py then indexes into AgentMemory via okf_to_agentmemory.py; idempotent via content hash
- hermes-okf-mirror.sh exports Hermes sessions from ~/.hermes/state.db into ~/data/hermes-okf/bundle as one .md per session
- Both scripts reside under ~/.hermes/scripts/

## Concepts
- OKF bundle
- AgentMemory indexing
- Obsidian vault

## Files
- `~/.startup/basic-memory/`
- `~/.hermes/scripts/nightly_okf_index.sh`
- `~/.hermes/scripts/hermes-okf-mirror.sh`

_Importance: 4 · Confidence: 1_
