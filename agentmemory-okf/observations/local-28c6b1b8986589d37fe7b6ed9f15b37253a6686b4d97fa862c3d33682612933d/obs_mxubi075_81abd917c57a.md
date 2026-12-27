---
type: CommandRun
title: Inspect desktop src routes and router usage
description: Routine reconnaissance of route definitions and app directory structure
resource: agentmemory://observation/obs_mxubi075_81abd917c57a
tags: ["React Router", "hash routing", "desktop app routing", "commandrun"]
timestamp: 2026-12-19T11:12:08.321567+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 3
confidence: 1
---
# Summary

Inspected the desktop app source to locate route definitions and identify where hash routing is used. The routes file centers chat as a default view, while router references are spread across plugin tests and utility modules.

## Facts
- Command ran in ~/.hermes/hermes-agent/apps/desktop/src
- app/routes.ts contains chat-related route logic at lines 41, 46-47, 83, 226, 228-229, 282, 289, and 298
- The app directory contains agents, agent-settings, artifacts, chat, command-center, command-palette, context-menu, contrib, cron, discovery, and other feature folders
- Files containing createHashRouter, HashRouter, or routes = [ include plugins/hermes-bots/canonical-group-peer-join.test.tsx, plugins/hermes-bots/data.roster.test.tsx, lib/preview-markdown-links.ts, lib/tour/run-tour.ts, and lib/browser-desktop-bridge.test.ts

## Concepts
- React Router
- hash routing
- desktop app routing

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/routes.ts`

_Importance: 3 · Confidence: 1_
