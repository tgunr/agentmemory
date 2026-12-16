---
type: CommandRun
title: Analyze built distribution for connection-switcher placement
description: Investigating where the connection-switcher component renders in the production bundle
resource: agentmemory://observation/obs_mtd4nbmn_b7797b044903
tags: ["production build analysis", "component rendering location", "fleet profile rail", "dist/assets inspection", "commandrun"]
timestamp: 2026-08-28T15:49:24.763840+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 5
confidence: 1
---
# Summary

The agent ran a series of grep commands on the production build assets to locate the rendering site of the `connection-switcher` and its relation to the sidebar/profile-rail. The results confirm the component is present in the bundle, specifically alongside 'profile-rail' references, which aligns with recent git history regarding the 'fleet profile rail' feature.

## Facts
- The component `connection-switcher` is found in `dist/assets/index-CuKMKC9i.js` at line 424.
- The term `profile-rail` appears frequently in the same bundle, suggesting a relationship.
- The `Info.plist` version check returned no immediate results in the grep output.
- Recent git history shows a major feature commit `fd565c80e9` titled "feat(desktop): fleet profile rail".

## Concepts
- production build analysis
- component rendering location
- fleet profile rail
- dist/assets inspection

## Files
- `$HOME/.hermes/hermes-agent/apps/desktop/dist/assets/index-CuKMKC9i.js`
- `$HOME/.hermes/hermes-agent/apps/desktop/Info.plist`
- `$HOME/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`
- `$HOME/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 5 · Confidence: 1_
