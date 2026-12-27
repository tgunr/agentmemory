---
type: CommandRun
title: Browser regression test of inlay color selector
description: carlton-stage-regression session on carltoncrafted.com Floral designs page
resource: agentmemory://observation/obs_mx9cjric_43efcea3feda
tags: ["browser automation", "CDP Chrome DevTools Protocol", "inlay color control", "select dropdown keyboard navigation", "regression testing", "commandrun"]
timestamp: 2026-12-04T18:58:20.292523+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

Executed a browser automation script via CDP to verify the inlay color control behavior on the Carlton Crafted staging site. The test confirmed the select dropdown exposes 16 color options, defaults to Red, and responds to keyboard ArrowDown navigation by switching both the dialog value and the color grid preview to Orange. This validates keyboard accessibility and two-way binding between the dialog selector and the inlay preview grid.

## Facts
- Navigated to https://carltoncrafted.com/designs/?cat=Floral, clicked a design card, selected solid inlay in the dialog
- #dialogInlayColor select element has 16 color options: Red (#ff0000) through White (#ffffff)
- Default value was #ff0000 (Red); after dispatching ArrowDown keyDown/keyUp via CDP, value changed to #ff8000 (Orange)
- #inlayColor grid also updated to #ff8000 and preview caption reads 'Approximate inlay preview'; active element remained dialogInlayColor
- Select computed style: appearance auto, color rgb(44, 40, 34), background rgb(255, 255, 255); visible at position [724.46, 483.60] size 80.4x28.4
- Tool: browser_exec, duration 7148ms, status ok, no error; workspace /Users/davec/.hermes/cache/browser-use/workspace/local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce

## Concepts
- browser automation
- CDP Chrome DevTools Protocol
- inlay color control
- select dropdown keyboard navigation
- regression testing

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce`

_Importance: 5 · Confidence: 1_
