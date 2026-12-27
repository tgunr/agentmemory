---
type: CommandRun
title: Browser regression test: solid/random inlay modes in enlarged view
description: Tests inlay preview switching on Floral-black.html design page
resource: agentmemory://observation/obs_mx9b6sjb_0bcdd1bc6bb6
tags: ["inlay preview", "regression test", "browser automation", "canvas pixel hashing", "commandrun"]
timestamp: 2026-12-04T18:20:15.479850+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

Ran an automated browser regression test exercising solid and random inlay grid styles in the enlarged design view, including a repeat-switch scenario. All modes rendered "Approximate inlay preview" status, modal image matched the design image, no JS errors occurred, and the repeat run produced a stable pixel hash, indicating deterministic rendering.

## Facts
- Page http://127.0.0.1:18753/Floral-black.html loaded; dialog opened with mode=grid='solid'
- Solid mode: status "Approximate inlay preview", modal image matches design image (modalMatches=True)
- Random mode: status "Approximate inlay preview", 77688 selected pixels, all still colored, modalMatches=True, no JS errors
- Repeat (gold then random): hash stable (473099271), no JS errors
- Test completed in 24038ms with exit_code 0, no errors

## Concepts
- inlay preview
- regression test
- browser automation
- canvas pixel hashing

## Files
- `Floral-black.html`

_Importance: 5 · Confidence: 1_
