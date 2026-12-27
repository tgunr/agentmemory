---
type: CommandRun
title: Browser thumbnail contrast comparison between live and candidate
description: carlton-stage-regression session, Gold preview style
resource: agentmemory://observation/obs_mx9e1dlv_08df7e4f4538
tags: ["browser automation", "thumbnail contrast regression", "CDP", "JavaScript execution", "commandrun"]
timestamp: 2026-12-04T19:40:01.699939+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

Ran a JavaScript contrast measurement in a browser session comparing decoded thumbnails on the live Carlton Crafted site against a local candidate server. Both loaded the same Floral category thumbnail at gold grid style, but the candidate rendered noticeably brighter pixels, suggesting a regression or difference in image decoding between environments.

## Facts
- Compared live https://carltoncrafted.com/designs/?cat=Floral vs candidate http://127.0.0.1:18753/Floral.html
- Same thumbnail target: /panels/thumbs/Floral/Part1/Dxf/1.dxf.png, rendered size [102, 201]
- Candidate thumbnail brighter: p50 96 vs live 68, p90 165 vs live 116
- Both thumbnails decoded complete with 'Gold preview' status
- Tool: browser_exec, duration 17314ms, exit code 0, no error

## Concepts
- browser automation
- thumbnail contrast regression
- CDP
- JavaScript execution

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce`

_Importance: 5 · Confidence: 1_
