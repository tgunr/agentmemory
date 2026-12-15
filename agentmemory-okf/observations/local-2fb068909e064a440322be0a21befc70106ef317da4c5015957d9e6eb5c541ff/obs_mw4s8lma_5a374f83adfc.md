---
type: file_edit
title: Improve window centering logic in Safari popup script
description: Switch from screen-based centering to anchor-based centering
resource: agentmemory://observation/obs_mw4s8lma_5a374f83adfc
tags: ["AppleScript window management", "Multi-monitor window positioning", "Window anchoring", "file_edit"]
timestamp: 2026-11-06T09:39:00.078821+00:00
source: agentmemory
session_id: local-2fb068909e064a440322be0a21befc70106ef317da4c5015957d9e6eb5c541ff
importance: 6
confidence: 1
---
# Summary

The script was updated to improve user experience on multi-monitor setups. Instead of centering on the entire desktop bounds (which can include empty space between screens), it now identifies the largest available Safari window to use as a centering anchor.

## Facts
- Replaces generic screen bounds centering with logic that finds the largest other Safari window to use as an anchor.
- Prevents popups from landing in gaps between monitors in multi-monitor setups.
- Uses AppleScript logic to iterate through windows and calculate area for anchoring.

## Concepts
- AppleScript window management
- Multi-monitor window positioning
- Window anchoring

## Files
- `/Users/davec/usr/bin/safari-popup-resize.sh`

_Importance: 6 · Confidence: 1_
