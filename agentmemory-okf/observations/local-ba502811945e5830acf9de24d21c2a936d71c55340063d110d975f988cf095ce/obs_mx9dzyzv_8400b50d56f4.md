---
type: CommandRun
title: Thumbnail contrast regression test: live vs candidate
description: browser_exec session carlton-stage-regression compared Floral category thumbnails
resource: agentmemory://observation/obs_mx9dzyzv_8400b50d56f4
tags: ["thumbnail contrast regression testing", "browser automation CDP", "staging vs live comparison", "画像コントラスト比較", "commandrun"]
timestamp: 2026-12-04T19:38:56.107605+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

A browser automation script ran a JavaScript snippet in two tabs (live and candidate) to compare thumbnail contrast for the Floral category. It clicked the gold grid-style filter, waited for load, then extracted red-channel histogram percentiles from the rendered thumbnail canvas. The candidate environment produced visibly higher contrast (higher P10/P50/P90/Max red values) than the live site while showing the same thumbnail target and Gold preview status, indicating a regression or intentional change in image rendering between environments.

## Facts
- Tool: browser_exec, duration 21223 ms, status ok, no error
- Compared live (https://carltoncrafted.com/designs/?cat=Floral) vs candidate (http://127.0.0.1:18753/Floral.html)
- Both pages applied gold grid-style filter and measured the same thumbnail target: /panels/thumbs/Floral/Part1/Dxf/1.dxf.png
- Live results: redP10=17, redP50=68, redP90=116, redMax=180, lit=7475, status=Gold preview
- Candidate results: redP10=21, redP50=96, redP90=165, redMax=231, lit=7830, status=Gold preview
- Candidate shows higher red-channel contrast at all percentiles than live
- Both thumbnails rendered at 102x201 actual pixels with data:image/png;base64 src
- Workspace: /Users/davec/.hermes/cache/browser-use/workspace/local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce

## Concepts
- thumbnail contrast regression testing
- browser automation CDP
- staging vs live comparison
- 画像コントラスト比較

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce`

_Importance: 5 · Confidence: 1_
