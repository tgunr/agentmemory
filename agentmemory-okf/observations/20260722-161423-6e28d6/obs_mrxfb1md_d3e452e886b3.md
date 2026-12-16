---
type: Search
title: Search for desktopSlashCommandTakesArgs usage
description: Locating implementations and references to slash command argument logic
resource: agentmemory://observation/obs_mrxfb1md_d3e452e886b3
tags: ["slash commands", "command argument expansion", "desktop-slash-commands", "search"]
timestamp: 2026-07-23T11:23:46.546299+00:00
source: agentmemory
session_id: 20260722_161423_6e28d6
importance: 4
confidence: 1
---
# Summary

Searched for the pattern `desktopSlashCommandTakesArgs` to understand how the desktop application handles slash commands that require arguments. Found its definition in the lib directory and its application within the chat composer hook.

## Facts
- The function `desktopSlashCommandTakesArgs` is exported from `@/lib/desktop-slash-commands`
- It is used in `use-composer-trigger.ts` to determine if a slash command should trigger argument expansion
- Total of 4 matches found across 2 files

## Concepts
- slash commands
- command argument expansion
- desktop-slash-commands

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/composer/hooks/use-composer-trigger.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 4 · Confidence: 1_
