---
type: CommandRun
title: Grep of desktop slash command types and catalog
description: Searched apps/desktop/src/lib/desktop-slash-commands.ts for slash/exec/alias/type patterns
resource: agentmemory://observation/obs_mt4ilwb2_b9ac99e035cd
tags: ["desktop slash commands", "TypeScript command catalog", "exec surface vs action surface", "commandrun"]
timestamp: 2026-08-22T15:10:17.290571+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

Ran grep on the desktop slash commands catalog to understand command types, surfaces, and aliases. The file distinguishes between action-based commands and exec-based commands that run on the backend via slash.exec/command.dispatch, with many commands carrying aliases for discoverability.

## Facts
- File defines SkillCatalogMap (line 26), DesktopActionId (line 46), DesktopPickerId (line 63), DesktopUnavailableReason (line 66)
- DesktopCommandSurface type includes { kind: 'exec' } variant (line 95); DesktopSlashArgumentMode is 'mixed' | 'options' | 'text' (line 118)
- exec() helper returns DesktopCommandSurface with kind 'exec' (line 137); backend-executed commands use surface: exec() to bypass slash.exec pipe
- Command catalog entries include /new (alias /reset), /help (alias /commands), /debug with exec(), and others with aliases like /fork, /learning, /memory-graph, /sessions, /switch, /tasks, /bg, /btw, /compact, /proactive
- /compress is explicitly an action (session.compress RPC), not exec

## Concepts
- desktop slash commands
- TypeScript command catalog
- exec surface vs action surface

## Files
- `apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 5 · Confidence: 1_
