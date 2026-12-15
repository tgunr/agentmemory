---
type: discovery
title: Explore Hermes-Bots storage usage and context management
description: Investigating how plugins access and utilize persistent storage
resource: agentmemory://observation/obs_mxmwtul2_225ddff6773f
tags: ["PluginContext", "persistent storage", "singleton pattern", "data migration", "discovery"]
timestamp: 2026-12-14T06:47:03.446966+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 5
confidence: 1
---
# Summary

The agent executed a complex grep and sed command to map out the storage architecture within the hermes-bots plugin. This reveals how the plugin interacts with `PluginContext` and which specific storage keys are being utilized for bot metadata and chat state.

## Facts
- The `hermes-bots` plugin uses a `PluginContext` to manage shared state and storage access.
- `shared.ts` implements a singleton-style pattern for `pluginCtx` with `getPluginCtx` and `setPluginCtx` accessors.
- The `plugin.tsx` file uses `ctx.storage?.get?.()` to retrieve keys such as `selected-roster-bot-v1`, `activity-toasts`, `group-chat-tombstones`, and `group-chats`.
- `data.ts` contains logic that awaits multiple storage keys like `BOT_META_V2_KEY` and `BOT_META_MIGRATION_KEY`.

## Concepts
- PluginContext
- persistent storage
- singleton pattern
- data migration

## Files
- `apps/desktop/src/plugins/hermes-bots/shared.ts`
- `apps/desktop/src/plugins/hermes-bots/plugin.tsx`
- `apps/desktop/src/plugins/hermes-bots/data.ts`

_Importance: 5 · Confidence: 1_
