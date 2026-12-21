---
type: CommandRun
title: Mouse click on category pencil returned 0,0 coords; dropdown did not open
description: Attempted real CDP mouse click on "Edit Business category" pencil inside editprofile iframe
resource: agentmemory://observation/obs_mxp7sv3a_5867f1600efd
tags: ["CDP Input.dispatchMouseEvent", "iframe contentDocument access", "getBoundingClientRect coordinate mapping", "aria-label element lookup", "editprofile iframe", "browser automation click failure", "Business category dropdown", "commandrun"]
timestamp: 2026-12-15T21:29:45.574994+00:00
source: agentmemory
session_id: local-4f15641842da7cc4d137988a526f126850c6c2efb31765537c7ad1614c608a57
importance: 4
confidence: 1
---
# Summary

The script attempted a real CDP mouse click on the category pencil button inside the editprofile iframe, but the computed coordinates were (0,0), indicating the element has a zero-size or non-rendered bounding rect (possibly hidden, offscreen, or in a collapsed container). The click at the viewport origin did nothing, and only the existing "Primary category:Home goods store" input was present afterward, so the category dropdown did not open. Next step likely needs scrolling the element into view or triggering the click via JS/event dispatch instead of raw coordinates.

## Facts
- Located iframe whose src includes 'editprofile' and queried element [aria-label="Edit Business category"]
- Computed page coordinates from element getBoundingClientRect + iframe getBoundingClientRect returned {'x': 0, 'y': 0}
- Dispatched CDP Input.dispatchMouseEvent mousePressed and mouseReleased at (0,0), button='left', clickCount=1, then slept 6 seconds
- Post-click inputs in iframe: only ['Primary category:Home goods store'] — no dropdown options appeared
- Success exit_code 0; workspace /Users/davec/.hermes/cache/browser-use/workspace/local-4f15641842da7cc4d137988a526f126850c6c2efb31765537c7ad1614c608a57

## Concepts
- CDP Input.dispatchMouseEvent
- iframe contentDocument access
- getBoundingClientRect coordinate mapping
- aria-label element lookup
- editprofile iframe
- browser automation click failure
- Business category dropdown

_Importance: 4 · Confidence: 1_
