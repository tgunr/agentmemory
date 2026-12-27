---
type: CommandRun
title: Mobile layout test via 390px iframe
description: browser_exec rendered /index.php?mobtest=1 in an iframe and captured metrics + screenshot
resource: agentmemory://observation/obs_mxm13muc_1167ea7cf113
tags: ["mobile layout testing", "iframe responsive design", "CSS grid", "screenshot capture", "commandrun"]
timestamp: 2026-12-13T15:58:52.260340+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 5
confidence: 1
---
# Summary

Executed JavaScript/Python in a browser to render the page inside a 390px-wide iframe and verify the mobile layout. The grid collapses to a single 339px column, but 6 of the images on the page are broken. A full-page screenshot was captured and saved to /tmp/atomm/mobile.jpg for visual review.

## Facts
- Tool: browser_exec, duration 3578ms, status ok, no error
- Created a 390x2600px iframe to test mobile layout
- Grid metrics: cols='339px', grid width 339px, height 3901px, document width 375px
- Found 9 product cards and 6 broken images (incomplete or naturalWidth===0)
- Screenshot saved as JPEG (quality 78) to /tmp/atomm/mobile.jpg
- Workspace: /Users/davec/.hermes/cache/browser-use/workspace/local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4

## Concepts
- mobile layout testing
- iframe responsive design
- CSS grid
- screenshot capture

## Files
- `/tmp/atomm/mobile.jpg`
- `/index.php?mobtest=1`

_Importance: 5 · Confidence: 1_
