---
type: FileRead
title: Read desktop slash commands definitions
description: Inspecting slash command configurations in desktop-slash-commands.ts
resource: agentmemory://observation/obs_ms6843v6_bd8c4bb261d5
tags: ["slash commands", "git merge conflict", "command pattern", "fileread"]
timestamp: 2026-07-29T15:12:21.133966+00:00
source: agentmemory
session_id: 20260729_083331_2ab38b
importance: 5
confidence: 1
---
# Summary

The user is examining the slash command definitions to understand available desktop interactions. A merge conflict was discovered in the file, specifically affecting the command implementations for /project, /skin, and /title.

## Facts
- The file contains a list of slash commands used in the desktop application.
- Commands include /yolo, /handoff, /profile, /project, /skin, /title, /help, /browser, /journey, /model, and /resume.
- There is a git merge conflict present in the file between HEAD and commit e9807edc0.
- The merge conflict involves differences in the /project, /skin, and /title command definitions.

## Concepts
- slash commands
- git merge conflict
- command pattern

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 5 · Confidence: 1_
