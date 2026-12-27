---
type: CommandRun
title: Searched workspace folder/project picker logic and page files
description: Ran grep and ls in web/src while investigating project folder handling
resource: agentmemory://observation/obs_mxyhkg9f_a946fd4073ef
tags: ["TypeScript", "workspace picker", "project folder mapping", "path deduplication", "React pages", "commandrun"]
timestamp: 2026-12-22T09:13:04.851415+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 4
confidence: 1
---
# Summary

The agent searched for project/folder-related code in the web frontend and listed available pages. The key finding is workspace picker logic in chat-workspaces.ts that prioritizes explicit project folders over discovered repositories and deduplicates by folder path.

## Facts
- Command ran in /Users/davec/.hermes/hermes-agent/web/src with exit code 0.
- Found lib/chat-workspaces.ts:48-73 describing flattening workspaces payload into picker rows: explicit project folders first, one row per folder for multi-folder projects, then discovered repos not covered by a project folder ordered by recency, deduplicated by path.
- Found lib/chat-workspaces.test.ts:15 with test titled lists project folders first, then repos by recency, deduped on path.
- pages directory includes AnalyticsPage.tsx, ChannelsCatalog.tsx, ChannelsPage tests and components, ChatPage tests and component, ConfigPage.tsx, CronPage.tsx, DocsPage.tsx, EnvPage.tsx, FilesPage.tsx, LogsPage.tsx, McpPage.tsx, ModelsPage.tsx, PairingPage.tsx, PluginsPage and tests, ProfileBuilderPage.tsx, ProfileCreationReceipt.tsx, ProfilesNotices.tsx, ProfilesPage.tsx and related tests.

## Concepts
- TypeScript
- workspace picker
- project folder mapping
- path deduplication
- React pages

## Files
- `/Users/davec/.hermes/hermes-agent/web/src/lib/chat-workspaces.ts`
- `/Users/davec/.hermes/hermes-agent/web/src/lib/chat-workspaces.test.ts`

_Importance: 4 · Confidence: 1_
