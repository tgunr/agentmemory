---
type: Search
title: Search found 41 files matching deep link / URL scheme patterns
description: search_files across /home/davec/.hermes/hermes-agent with pattern hermes://|deep link|deeplink|url scheme
resource: agentmemory://observation/obs_mxuaghf8_c650f6c41ed3
tags: ["deep linking", "URL scheme", "hermes:// protocol", "deeplink dialog", "search"]
timestamp: 2026-12-19T10:42:57.716595+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 5
confidence: 1
---
# Summary

A file search was executed to locate references to Hermes deep links and URL schemes across the codebase. It returned 41 matching files (truncated at 40), indicating widespread usage of hermes:// URLs and deep link handling in the desktop app, CLI, agent, and TUI gateway components. This matters because it surfaces the key files implementing deep link routing, session resume flows, and URL lifecycle logic.

## Facts
- Tool: search_files, status: ok, duration: 741ms, no error
- Pattern searched: hermes://|deep link|deeplink|url scheme
- Search path: /home/davec/.hermes/hermes-agent, file glob: *.{py,md,ts,tsx,js}, limit: 40
- Total count: 41, truncated: true, total_count_is_lower_bound: true
- 40 files returned including apps/desktop/src/app/contrib/mcp-install-deeplink-dialog.tsx
- 40 files returned including apps/desktop/src/app/session/hooks/use-session-actions/owner-url-lifecycle.test.tsx
- 40 files returned including apps/desktop/src/app/shell/hooks/use-overlay-routing.ts
- 40 files returned including agent/billing_links.py

## Concepts
- deep linking
- URL scheme
- hermes:// protocol
- deeplink dialog

## Files
- `/home/davec/.hermes/hermes-agent/apps/desktop/src/app/contrib/mcp-install-deeplink-dialog.tsx`
- `/home/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/owner-url-lifecycle.test.tsx`
- `/home/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-overlay-routing.ts`
- `/home/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/history-position.ts`
- `/home/davec/.hermes/hermes-agent/agent/billing_links.py`
- `/home/davec/.hermes/hermes-agent/apps/desktop/src/app/contrib/hooks/use-desktop-integrations.ts`

_Importance: 5 · Confidence: 1_
