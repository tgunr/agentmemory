---
type: discovery
title: Probed Atomm community navigations API
description: browser_exec fetched an XTool/Atomm endpoint to find a projects-list endpoint
resource: agentmemory://observation/obs_mxkvkdgo_734a4309a76c
tags: ["browser_exec", "JavaScript fetch", "Atomm API", "XTool community endpoint", "API endpoint discovery", "tag taxonomy metadata", "discovery"]
timestamp: 2026-12-12T20:36:09.384894+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 4
confidence: 1
---
# Summary

The agent used browser_exec to probe the Atomm/XTool community API from page context while searching for a projects-list endpoint. The navigations endpoint succeeded but returned category/tag metadata only in the captured prefix, indicating further targeted probing may be needed.

## Facts
- browser_exec ran a JavaScript fetch from page context against https://xcs-api.xtool.com/community/v3/web/allpage/navigations?pageSource=allpage&processingType=laser&craft=laser
- HTTP status was 200 and response JSON had code 0 with data.tagTypes
- tagTypes included Explore, Christmas, Thanksgiving, Home Decor, and Wedding categories with nested tag ids/names/codes and cover image URLs
- Home Decor contained tags such as Door Signs, Clocks, Storage Boxes, Coasters, Tumblers, Maps, Cutting Boards, Ornaments, Frames, Wall Arts, Candle Holders, Lamps, Key Holders, Vases, Mirrors, and Decor
- The response was truncated by slice(0, 2000), so the full payload and any project-list endpoint details were not captured

## Concepts
- browser_exec
- JavaScript fetch
- Atomm API
- XTool community endpoint
- API endpoint discovery
- tag taxonomy metadata

_Importance: 4 · Confidence: 1_
