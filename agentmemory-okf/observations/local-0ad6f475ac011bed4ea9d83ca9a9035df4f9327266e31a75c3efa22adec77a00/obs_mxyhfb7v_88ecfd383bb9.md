---
type: CommandRun
title: Search codebase for folder and primary path references
description: Terminal grep across web/src and apps in hermes-agent
resource: agentmemory://observation/obs_mxyhfb7v_88ecfd383bb9
tags: ["grep", "chat workspaces", "primary path", "workspace folders", "commandrun"]
timestamp: 2026-12-22T09:09:05.035610+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 4
confidence: 1
---
# Summary

The search identified the main workspace folder management and API code plus related tests. Generated desktop artifacts also matched but are not primary source locations.

## Facts
- Command completed successfully with exit code 0.
- Source matches in web/src: lib/chat-workspaces.ts, lib/api.ts, and lib/chat-workspaces.test.ts.
- Source matches in apps/desktop/src: types/hermes.ts and several chat sidebar tests including workspace-groups.test.ts.
- Additional matches were generated desktop build, release, and node_modules artifacts.

## Concepts
- grep
- chat workspaces
- primary path
- workspace folders

## Files
- `web/src/lib/chat-workspaces.ts`
- `web/src/lib/api.ts`
- `web/src/lib/chat-workspaces.test.ts`
- `apps/desktop/src/types/hermes.ts`
- `apps/desktop/src/app/chat/sidebar/projects/workspace-groups.test.ts`

_Importance: 4 · Confidence: 1_
