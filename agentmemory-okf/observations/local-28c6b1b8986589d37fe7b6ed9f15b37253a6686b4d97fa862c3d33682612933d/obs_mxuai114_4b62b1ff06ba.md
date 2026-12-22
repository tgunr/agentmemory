---
type: CommandRun
title: Grep located resolveDeepLinkAction in Hermes desktop source
description: Terminal search in /home/davec/.hermes/hermes-agent/apps/desktop/src
resource: agentmemory://observation/obs_mxuai114_4b62b1ff06ba
tags: ["deep link routing", "TypeScript discriminated union kind checks", "Hermes desktop app", "commandrun"]
timestamp: 2026-12-19T10:44:09.784933+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 4
confidence: 1
---
# Summary

A terminal grep command explored the Hermes desktop app source to find where resolveDeepLinkAction is defined and used. It confirmed the function lives in lib/deeplink-routes.ts and is consumed by use-desktop-integrations.ts, which handles deep link kinds for popout, mcp install, and skill payloads. This maps out the deep link routing surface for potential changes.

## Facts
- Command searched for resolveDeepLinkAction and kind === patterns across .ts/.tsx files, excluding tests
- resolveDeepLinkAction is defined in lib/deeplink-routes.ts:29
- It is imported and called in app/contrib/hooks/use-desktop-integrations.ts at lines 10 and 485
- kind === checks found at lines 401 (popout), 479 (mcp install), 545 (skill)
- Command exit code 0, no error, duration 359ms

## Concepts
- deep link routing
- TypeScript discriminated union kind checks
- Hermes desktop app

## Files
- `lib/deeplink-routes.ts`
- `app/contrib/hooks/use-desktop-integrations.ts`

_Importance: 4 · Confidence: 1_
