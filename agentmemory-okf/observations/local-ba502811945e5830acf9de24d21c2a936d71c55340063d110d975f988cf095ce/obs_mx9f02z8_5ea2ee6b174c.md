---
type: CommandRun
title: Browser automation test: Circular category preview comparison
description: carlton-circular-confirm session on carltoncrafted.com
resource: agentmemory://observation/obs_mx9f02z8_5ea2ee6b174c
tags: ["browser automation", "CDP (Chrome DevTools Protocol)", "canvas pixel analysis", "inlay preview testing", "grid style comparison", "commandrun"]
timestamp: 2026-12-04T20:07:00.884609+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

Executed a browser automation script via CDP to compare solid vs random grid-style previews for 6 designs in the Circular category on carltoncrafted.com. The script captured canvas pixel data, counted red inlay pixels, and verified all designs maintain 'Approximate inlay preview' status across both grid modes with no errors. This confirms preview behavior consistency for the Circular category.

## Facts
- URL tested: https://carltoncrafted.com/designs/?cat=Circular
- 6 designs previewed: e101, e102, e105, e109, e112, e118
- All designs show 'Approximate inlay preview' status in both solid and random grid styles
- Shuffle checkbox visible: True
- Inlay red pixel counts range from 54,250 (e112) to 119,135 (e118)
- Distinct colors per design: ~450-452
- No JavaScript errors captured
- Execution duration: ~26 seconds, status ok
- Workspace: /Users/davec/.hermes/cache/browser-use/workspace/local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce

## Concepts
- browser automation
- CDP (Chrome DevTools Protocol)
- canvas pixel analysis
- inlay preview testing
- grid style comparison

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce`

_Importance: 5 · Confidence: 1_
