---
type: CommandRun
title: Hermes profile directory structure discovered
description: Terminal search under /Users/davec/.hermes/profiles revealed multiple profile roots
resource: agentmemory://observation/obs_mt9wkm0q_4c2a8776ae8a
tags: ["Hermes profiles", "profile directory structure", "commandrun"]
timestamp: 2026-08-26T09:40:02.805160+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 4
confidence: 1
---
# Summary

Explored the Hermes profiles directory to understand its layout and locate any uplauncher binary. Found multiple named profiles with a consistent internal directory structure, suggesting a profile-based application or agent framework. The uplauncher binary search results were not visible due to output truncation.

## Facts
- Profiles found: personal, develop, ranch, shop, default (listing truncated)
- Each profile shares a standard subdirectory layout: home, pairing, cache, bin, plans, plugins, image_cache, skins, workspace, webui_state, sessions, logs, hooks, skills, assets, memories, audio_cache, cron
- The develop profile additionally contains: pending_messages, sandboxes, platforms, desktop, lsp, state
- Commands to locate uplauncher/hermes-uplauncher binaries and check PATH were included but output was truncated before those results appeared

## Concepts
- Hermes profiles
- profile directory structure

## Files
- `/Users/davec/.hermes/profiles`

_Importance: 4 · Confidence: 1_
