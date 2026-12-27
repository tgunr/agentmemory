---
type: CommandRun
title: Test large inlay and ambiguous backing fallback
description: browser_exec session carlton-stage-regression verifying preview behavior via canvas pixel inspection
resource: agentmemory://observation/obs_mx9b48oe_5b87b9acd5d8
tags: ["browser_exec", "canvas pixel sampling via getImageData", "inlay preview fallback", "grid-style radio selection (original vs solid)", "dataset thumb/visible attributes", "commandrun"]
timestamp: 2026-12-04T18:18:16.430526+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 6
confidence: 1
---
# Summary

A browser-based test exercised the design preview for a large inlay and for ambiguous backing patterns. Results confirm large inlays render an approximate preview over a solid backing, while ambiguous cases correctly fall back to showing the original image. This validates the preview/status and fallback logic end to end.

## Facts
- browser_exec run completed successfully (exit_code 0) in 6436ms on session carlton-stage-regression; task id local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce.
- Large inlay case: a 100x100 canvas thumbnail with white fill and nested black strokeRects (4,4,92,92) and (9,9,82,82) was assigned to .design dataset.thumb with dataset.visible='yes'; grid-style solid was clicked; after 3s preview-status read "Approximate inlay preview", backing pixel at (6,6) = [0,0,0,255] (black), inlay pixel at (50,50) = [255,0,0,255] (red).
- Split backing case: thumbnail canvas included a diagonal line (moveTo/lineTo across full height) plus a rect (15,25,20,30); grid-style original then solid were clicked; ambiguous check returned status "Original shown — inlay areas unclear" with originalShown true (img.src === dataset.thumb), confirming fallback to the original image when inlay/backing is ambiguous.

## Concepts
- browser_exec
- canvas pixel sampling via getImageData
- inlay preview fallback
- grid-style radio selection (original vs solid)
- dataset thumb/visible attributes

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce`

_Importance: 6 · Confidence: 1_
