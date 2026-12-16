---
type: Error
title: browser_exec failed during JS evaluation
description: Execution of complex browser automation script failed
resource: agentmemory://observation/obs_mx90p02t_ce14c13eb3b6
tags: ["browser automation", "CDP (Chrome DevTools Protocol)", "JS evaluation", "mobile emulation", "canvas image processing", "error"]
timestamp: 2026-12-04T13:26:29.285105+00:00
source: agentmemory
session_id: 20261204_072418_cc85d5
importance: 5
confidence: 1
---
# Summary

An attempt to run a complex browser automation script designed to test keyboard closing, mobile viewport fitting, and image bounding box calculations failed. The traceback indicates the error happened during JavaScript evaluation within the browser harness.

## Facts
- The script attempted to calculate ink bounds of an image using a canvas element.
- The script included CDP commands for keyboard events (Escape key) and mobile device emulation (375x667).
- The execution failed with a Python traceback in `browser_harness/helpers.py` during `_js_evaluate`.
- Error occurred while running `browser_use_shot.py`.

## Concepts
- browser automation
- CDP (Chrome DevTools Protocol)
- JS evaluation
- mobile emulation
- canvas image processing

## Files
- `/Users/davec/.hermes/hermes-agent/tools/browser_use_shot.py`

_Importance: 5 · Confidence: 1_
