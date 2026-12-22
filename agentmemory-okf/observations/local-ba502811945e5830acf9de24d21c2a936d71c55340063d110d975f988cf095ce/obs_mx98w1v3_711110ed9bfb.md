---
type: CommandRun
title: Verified grid controls and preview modes on carltoncrafted.com live site
description: browser_exec ran JS via CDP on the Floral designs page to test gold/solid/random inlay previews
resource: agentmemory://observation/obs_mx98w1v3_711110ed9bfb
tags: ["browser automation", "CDP (Chrome DevTools Protocol)", "JavaScript execution in browser", "preview mode testing", "grid controls", "modal dialog testing", "E2E regression testing", "commandrun"]
timestamp: 2026-12-04T17:15:55.119493+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

A browser automation script verified the updated controls on the live Carlton Crafted site. It opened the Floral category page, confirmed four grid-style radio options, switched the Lotus Flower design to gold preview mode, then changed to solid inlay with a blue color. The final modal check reported that the original image was shown with no JavaScript errors, indicating the preview flow completed without client-side failures.

## Facts
- Tool: browser_exec, duration 13381 ms, status ok, no errors
- Target URL: https://carltoncrafted.com/designs/?cat=Floral
- Grid controls found: Black on white, Gold on black, Solid inlay, Random inlay
- Gold preview for loto.svg.png showed status 'Gold preview', medianRed 162, modal open, selected 'gold'
- Solid inlay selected with color #0080ff, 16 color options available
- Modal output: 'Original shown — preview unavailable', modalMatches true, errors empty
- Workspace: /Users/davec/.hermes/cache/browser-use/workspace/local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce

## Concepts
- browser automation
- CDP (Chrome DevTools Protocol)
- JavaScript execution in browser
- preview mode testing
- grid controls
- modal dialog testing
- E2E regression testing

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce`

_Importance: 5 · Confidence: 1_
