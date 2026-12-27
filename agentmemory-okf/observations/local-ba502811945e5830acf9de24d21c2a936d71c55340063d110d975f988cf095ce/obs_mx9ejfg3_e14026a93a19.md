---
type: CommandRun
title: Browser regression test for Floral.html rendering
description: Session: carlton-stage-regression
resource: agentmemory://observation/obs_mx9ejfg3_e14026a93a19
tags: ["browser automation", "CDP (Chrome DevTools Protocol)", "canvas pixel hashing", "regression testing", "image comparison", "commandrun"]
timestamp: 2026-12-04T19:54:03.891418+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

A browser automation script ran via CDP to verify rendering on Floral.html. It clicked the solid grid style and confirmed the canvas pixel hash remained unchanged (636904898). It then opened the random shuffle dialog, verified 164,535 red pixels selected with 739 distinct colors, and ran 3 shuffle iterations where each new image loaded quickly (39-58ms), changed the canvas hash, and matched the lightbox modal source with no console errors.

## Facts
- Tool: browser_exec, duration: 16158ms, status: ok
- Target URL: http://127.0.0.1:18753/Floral.html?v=cdf
- Solid rendering test: hash unchanged (636904898), unchanged=True
- Random/shuffle modal: shuffleVisible=True, selected pixels=164535, distinctColors=739, hueBins=[0,32848,32888,32980,32802,33017], modalMatches=True, errors=[]
- Shuffle loop: 3 iterations, all loaded=True, changed=True, modalMatches=True, errors=[], elapsedMs 39-58
- Workspace path: /Users/davec/.hermes/cache/browser-use/workspace/local-ba502811...

## Concepts
- browser automation
- CDP (Chrome DevTools Protocol)
- canvas pixel hashing
- regression testing
- image comparison

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/local-ba502811945e5830acf9de2`

_Importance: 5 · Confidence: 1_
