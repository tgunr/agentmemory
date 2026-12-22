---
type: CommandRun
title: Short URL resolution reveals TikTok video link
description: Resolved tiktok.com/t/ZP8cMCMKA/ via curl redirect chain
resource: agentmemory://observation/obs_mtkdl0w9_2fcc9a7582ab
tags: ["URL shortening", "HTTP redirect", "curl", "TikTok", "commandrun"]
timestamp: 2026-09-02T17:33:57.317659+00:00
source: agentmemory
session_id: 20260902_123317_a79a91
importance: 3
confidence: 1
---
# Summary

The agent resolved a TikTok short URL by running curl with redirect following and a browser user agent. The short link t/ZP8cMCMKA/ redirects via HTTP/2 301 to a specific TikTok video posted by user @mohs3njohari with video ID 7677615492986703122, which returns HTTP/2 200. This reveals the destination of the shortened link.

## Facts
- Executed Python code using hermes_tools.terminal module to run curl
- Target short URL: https://www.tiktok.com/t/ZP8cMCMKA/
- Used curl -sI -L with a Chrome user agent header to follow redirects
- HTTP/2 301 redirect to https://www.tiktok.com/@mohs3njohari/video/7677615492986703122?_r=1&_t=ZP-99P1Nok9gel
- Final response: HTTP/2 200
- Exit code 0, duration 22.41 seconds, output captured successfully

## Concepts
- URL shortening
- HTTP redirect
- curl
- TikTok

_Importance: 3 · Confidence: 1_
