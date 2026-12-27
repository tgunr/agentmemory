---
type: CommandRun
title: Browser regression test for random grid-style inlay preview
description: Session: carlton-stage-regression, task local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
resource: agentmemory://observation/obs_mx9dt8ru_e667946e0e83
tags: ["browser automation regression testing", "canvas pixel sampling", "inlay preview", "grid-style random", "CDP JavaScript execution", "commandrun"]
timestamp: 2026-12-04T19:33:42.186382+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

Executed a browser regression test that rendered black nested rectangle artwork on canvas, assigned it as a card thumbnail, switched the grid style to random, and sampled pixel colors at multiple locations to verify the inlay preview rendering. All color samples were captured successfully with no errors, confirming the random grid-style path produces the expected approximate inlay preview with distinct color regions.

## Facts
- Browser_exec tool ran JavaScript against http://127.0.0.1:18753/Floral.html over 7841ms
- Test drew black nested strokeRect artwork on a 200x200 canvas, set as card thumbnail, clicked grid-style value "random"
- Pixel samples returned: outside [32,32,32,255], inlayTop [0,209,67,255], inlayMiddle [131,0,255,255], inlayBottom [255,161,0,255], design [0,0,0,255], nestedInlay [255,215,0,255], nestedDesign [0,0,0,255], secondDesign [0,0,0,255]
- Preview status was "Approximate inlay preview"; exit code 0, success true
- Workspace path: /Users/davec/.hermes/cache/browser-use/workspace/local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce

## Concepts
- browser automation regression testing
- canvas pixel sampling
- inlay preview
- grid-style random
- CDP JavaScript execution

## Files
- `http://127.0.0.1:18753/Floral.html`

_Importance: 5 · Confidence: 1_
