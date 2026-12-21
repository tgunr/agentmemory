---
type: Search
title: Search for allpage API endpoints in atomm JS bundles
description: Grep of /tmp/atomm/*.js for allpage-related route patterns
resource: agentmemory://observation/obs_mxkvkwgk_0b9191d50f6b
tags: ["minified JavaScript bundle analysis", "API endpoint discovery via grep", "Nuxt icon components (NuxtIconSvg, NuxtIcon)", "tRPC-style B() endpoint helper pattern", "xtool ecosystem constants and app links", "search"]
timestamp: 2026-12-12T20:36:34.004030+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 4
confidence: 1
---
# Summary

The agent searched minified JavaScript bundles in /tmp/atomm for allpage-related API routes to locate community page endpoints. The search returned only two allpage routes (v3 navigations and v2 search) plus unrelated process-para endpoints and xtool app/download constants, suggesting allpage functionality may be implemented elsewhere or referenced differently.

## Facts
- Grep across /tmp/atomm/*.js found two allpage endpoints: /community/v3/web/allpage/navigations (1 match) and /community/v2/web/allpage/search (1 match)
- No other allpage route patterns appeared in the top results after sorting by frequency
- Bundles also contain process-para API definitions: v1/v2 process-para/similar, convert, convert-targets, save-in-studio, has-saved, down/cancel-down, and /community/v1/web/action/users
- Constants present in bundles: s.xtool.com/software download URL, applink.xtool.com / applink-test.makextool.com app links, xtool.cn/pages/software-download and support.xtool.com/software-download, doc URLs s.xtool.com/doc/editor/open-v2-file and s.makextool.com/doc/editor/open-v2-file, version 1.7.0, blog links atomm.com and atomm.com.cn about resize slots
- Output included large minified JS (NuxtIconSvg/NuxtIcon components, B({url,method,paramTy,respTy}) endpoint helper pattern) and was truncated

## Concepts
- minified JavaScript bundle analysis
- API endpoint discovery via grep
- Nuxt icon components (NuxtIconSvg, NuxtIcon)
- tRPC-style B() endpoint helper pattern
- xtool ecosystem constants and app links

## Files
- `/tmp/atomm/*.js`

_Importance: 4 · Confidence: 1_
