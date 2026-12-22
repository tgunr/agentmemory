---
type: CommandRun
title: Hermes profile list and kanban board status
description: Ran hermes profile list and hermes kanban list in /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_muqkq7fr_8eb6f3af6199
tags: ["hermes CLI", "profile management", "kanban board", "multiplexed gateway credential sharing", "commandrun"]
timestamp: 2026-10-02T06:20:15.781187+00:00
source: agentmemory
session_id: 20261002_011838_908e51
importance: 5
confidence: 1
---
# Summary

Listed hermes profiles and kanban board to check agent state. Found credential sharing warnings between default profile and six other profiles (ai, cc, ollama, ranch, shop, systems), which blocks multiplexed gateway migration. Board shows an in-progress task validating the image-tagging workflow and several completed setup/classification tasks.

## Facts
- Working directory: /Users/davec/.hermes/hermes-agent
- Profiles: default (kilo-auto/efficient), ai (tencent/hy3:free), cc (kilo-auto/free), designer (kilo-auto/efficient), ollama (/Users/davec/MCP_Local/tur), personal (tencent/hy3:free), ranch (kilo-auto/balanced), shop (tencent/hy3:free), systems (kilo-auto/efficient)
- All gateways running; aliases: ai=ai, designer=designer, personal=personal, ranch=ranch, shop=shop, systems=sys
- Warnings: ai, cc, ollama, ranch, shop, systems share email credential with default; multiplexed gateway parks duplicates and hermes gateway migrate --multiplex refuses until resolved
- Kanban tasks include t_f8d7ce26 (todo, default, category tags for images), t_c971f783 (running, default, validate complete image-tagging workflow), several done tasks
- Exit code: 0

## Concepts
- hermes CLI
- profile management
- kanban board
- multiplexed gateway credential sharing

## Files
- `/Users/davec/.hermes/hermes-agent`

_Importance: 5 · Confidence: 1_
