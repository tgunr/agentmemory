---
type: CommandRun
title: Execute browser script to test bridge reliability
description: Testing repeated CcRevealInFinder calls on a fresh page load
resource: agentmemory://observation/obs_mxqhnvab_78ea7a314a9e
tags: ["JavaScript bridge", "TypeError: Failed to fetch", "browser-native communication", "CcRevealInFinder", "commandrun"]
timestamp: 2026-12-16T18:53:34.883603+00:00
source: agentmemory
session_id: local-1929406720fe077e3d538f79335f3f072ad07790752cd17662d067307bc51b62
importance: 6
confidence: 1
---
# Summary

A test script was run in the browser to check the stability of the Javascript-to-native bridge (CcRevealInFinder). The test revealed that the bridge helper is unavailable, causing immediate fetch failures when calling the reveal method.

## Facts
- The script executes four sequential calls to window.CcRevealInFinder.reveal
- Target URL: https://carltoncrafted.com/admin/marks.php?section=designs
- All four calls failed with status 'helper_unavailable'
- Error detail: TypeError: Failed to fetch
- Latency for failures was extremely low (1-2ms), indicating an immediate rejection

## Concepts
- JavaScript bridge
- TypeError: Failed to fetch
- browser-native communication
- CcRevealInFinder

_Importance: 6 · Confidence: 1_
