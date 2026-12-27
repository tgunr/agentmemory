---
type: Search
title: Electron deep link protocol registration and docs
description: Grep of apps/desktop/electron/main.ts and docs for hermes:// URL scheme handling
resource: agentmemory://observation/obs_mxubf7jj_089927365aea
tags: ["Electron deep linking", "registerDeepLinkProtocol", "hermes:// URL scheme", "hermes-dev dev protocol", "legacy plugin deep link routes", "search"]
timestamp: 2026-12-19T11:09:57.871913+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 5
confidence: 1
---
# Summary

The agent searched the desktop Electron main process to confirm how the hermes:// URL scheme is registered and documented. The findings show a dev/prod protocol split (hermes-dev vs hermes) and legacy plugin deep link routes handled in a shared dialog, which matters for verifying deep link behavior and docs accuracy.

## Facts
- apps/desktop/electron/main.ts line 235 imports extractDeepLink, handleLaunchDeepLink, and registerDeepLinkProtocol as registerDeepLinkProtocolWith from './deep-link-protocol'.
- Line 16642 defines const HERMES_PROTOCOL = DEV_SERVER ? 'hermes-dev' : 'hermes'.
- Deep link URLs are built as `${HERMES_PROTOCOL}://${queued.kind}/${encodeURIComponent(queued.name)}` (line 16763).
- registerDeepLinkProtocol() at lines 16771-16785 calls registerDeepLinkProtocolWith with app, protocol: HERMES_PROTOCOL, env: process.env, and defaultApp: Boolean(process.defaultApp); it is invoked at line 16785 and again at line 16930.
- Docs in apps/docs/content/en/user-guide/features/plugins.md line 570 state Hermes Desktop registers the hermes:// URL scheme; lines 602-603 say legacy hermes://plugin-agent/… and hermes://plugin-desktop/… URLs route into the same dialog, with dev builds using hermes-dev.

## Concepts
- Electron deep linking
- registerDeepLinkProtocol
- hermes:// URL scheme
- hermes-dev dev protocol
- legacy plugin deep link routes

## Files
- `apps/desktop/electron/main.ts`
- `apps/docs/content/en/user-guide/features/plugins.md`

_Importance: 5 · Confidence: 1_
