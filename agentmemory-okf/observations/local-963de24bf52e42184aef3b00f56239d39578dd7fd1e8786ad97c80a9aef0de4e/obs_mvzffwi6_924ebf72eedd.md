---
type: Search
title: Grep 'chat' view constants and deep-link usage in desktop app
description: Located chat view references and settings deep-link files under apps/desktop/src
resource: agentmemory://observation/obs_mvzffwi6_924ebf72eedd
tags: ["desktop app routing", "deep linking", "view constants", "settings navigation", "grep code search", "search"]
timestamp: 2026-11-02T15:41:54.889228+00:00
source: agentmemory
session_id: local-963de24bf52e42184aef3b00f56239d39578dd7fd1e8786ad97c80a9aef0de4e
importance: 3
confidence: 1
---
# Summary

Ran two greps in the Hermes desktop app source to find where the 'chat' view is referenced and which modules handle deep-link handling. The 'chat' view is only referenced in a few places (open-target list, a bridge test, and route filtering test), while deep-link logic is pervasive across settings screens and capabilities tabs. This maps the navigation/routing surface relevant to chat-view routing and settings deep links.

## Facts
- 'chat' string is defined in HermesOpenTarget list at apps/desktop/src/lib/hermes-open-target.ts:22
- apps/desktop/src/lib/browser-desktop-bridge.test.ts:314 asserts url.searchParams.get('view') is 'chat'
- apps/desktop/src/app/contrib/surfaces.app-routes.test.tsx:42 filters APP_ROUTES excluding view === 'chat' and overlay views
- Deep-link identifiers (deep-link/onDeepLink/deeplink) appear broadly across apps/desktop/src/app/settings/* and apps/desktop/src/app/capabilities/* (connectors-tab.tsx, plugins-tab.tsx)
- Key deep-link helper: apps/desktop/src/app/settings/use-setting-deep-link.ts; manifest: settings-manifest.ts; search: use-settings-search.ts
- Search excluded test files for deep-link listing; command exit code 0

## Concepts
- desktop app routing
- deep linking
- view constants
- settings navigation
- grep code search

## Files
- `apps/desktop/src/lib/hermes-open-target.ts`
- `apps/desktop/src/lib/browser-desktop-bridge.test.ts`
- `apps/desktop/src/app/contrib/surfaces.app-routes.test.tsx`
- `apps/desktop/src/app/settings/use-setting-deep-link.ts`
- `apps/desktop/src/app/settings/settings-manifest.ts`
- `apps/desktop/src/app/settings/use-settings-search.ts`
- `apps/desktop/src/app/capabilities/connectors/connectors-tab.tsx`
- `apps/desktop/src/app/capabilities/plugins/plugins-tab.tsx`

_Importance: 3 · Confidence: 1_
