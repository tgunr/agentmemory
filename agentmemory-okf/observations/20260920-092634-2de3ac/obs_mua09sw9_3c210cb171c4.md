---
type: CommandRun
title: Checked unified logs for DXF QuickLook launch
description: macOS Quick Look extension diagnostics via log show
resource: agentmemory://observation/obs_mua09sw9_3c210cb171c4
tags: ["macOS Quick Look", "quicklookd", "unified logging", "log show", "DXF QuickLook extension", "com.davec.DXFQuickLook", "commandrun"]
timestamp: 2026-09-20T16:03:19.301859+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 3
confidence: 1
---
# Summary

This diagnostic checked whether the DXF QuickLook extension was launching by querying recent macOS unified logs. No relevant quicklookd activity or extension faults appeared in the last 30 seconds, so the log window did not capture evidence of an extension launch failure.

## Facts
- Ran log show --last 30s with predicate process == "quicklookd" OR processImagePath CONTAINS "DXF", then filtered with grep -i dxf.
- The quicklookd log section returned no matching output.
- Ran log show --last 30s with predicate eventMessage CONTAINS "com.davec.DXFQuickLook".
- The extension faults output contained only the log show command invocation itself, with no DXF QuickLook extension faults or launch errors.
- The command exited with code 0.

## Concepts
- macOS Quick Look
- quicklookd
- unified logging
- log show
- DXF QuickLook extension
- com.davec.DXFQuickLook

_Importance: 3 · Confidence: 1_
