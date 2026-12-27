---
type: Search
title: Searched connection-switcher.tsx for connection registry references
description: Pattern search in sidebar connection switcher component for connections, noGateways, and activeConnectionId
resource: agentmemory://observation/obs_muo8ciqk_397cf5a5f64f
tags: ["connection-switcher UI component", "connection display utilities", "activeConnectionId state", "noGateways filtering", "TypeScript/React imports", "search"]
timestamp: 2026-09-30T14:58:09.496131+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 2
confidence: 1
---
# Summary

A targeted search was performed in the desktop chat sidebar connection switcher to locate connection registry, noGateways, and activeConnectionId references. The result was truncated after six matches, revealing imports for connection display and utility helpers rather than the actual connection logic. This indicates further searching is needed to understand the component's connection behavior.

## Facts
- Search was run against /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx with pattern "registry?\.connections|noGateways|activeConnectionId", context=6, limit=6, output_mode=content.
- Result reported total_count 72 with total_count_is_lower_bound=true, and truncated=true, so 72 is only a lower bound and more matches exist.
- Only the first chunk of matches was returned, showing import lines 22-27 from '@/lib/connection-display', '@/lib/haptics', '@/lib/icons', and '@/lib/utils'.
- Imported names visible include connectionTooltip and sortConnectionsForDisplay from '@/lib/connection-display', triggerHaptic from '@/lib/haptics', Loader2 from '@/lib/icons', and cn from '@/lib/utils'.
- Further results are available via offset=6 or a narrower pattern/file_glob.

## Concepts
- connection-switcher UI component
- connection display utilities
- activeConnectionId state
- noGateways filtering
- TypeScript/React imports

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`

_Importance: 2 · Confidence: 1_
