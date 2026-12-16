---
type: Observation
title: Kanban comment on concurrency hotspot
description: Documenting file collision risks and deployment protocols
resource: agentmemory://observation/obs_mxoocx1m_5fded0ab2bb9
tags: ["concurrency hotspot", "merge protocol", "sha256 verification", "delegation pattern", "observation"]
timestamp: 2026-12-15T12:25:28.906269+00:00
source: agentmemory
session_id: local-f21014902582909c1db11a9ccf911e44f682b330d6786b66039e9d3ba6c61261
importance: 7
confidence: 1
---
# Summary

A warning was posted to the kanban board regarding high-risk file concurrency in the 'cc' site directory. It establishes a strict merge-on-top protocol to prevent regressions during multi-task concurrent edits.

## Facts
- Concurrent editing hotspot identified: /alpha/sites/cc/admin/admin-lib.php, /alpha/sites/cc/designs/index.php, and /alpha/sites/cc/admin/design-selection.js
- Affected tasks: t_e30ffb16 (selection), t_a8e6443f (Finder/designs-paths.php), and t_5447eff8 (popup)
- Current architecture: cc_admin_designs_root now delegates to cc_designs_root
- Mandatory deployment rule: fetch live sha256 immediately before deploying, merge on top of current live, and verify checkbox counts after

## Concepts
- concurrency hotspot
- merge protocol
- sha256 verification
- delegation pattern

## Files
- `/alpha/sites/cc/admin/admin-lib.php`
- `/alpha/sites/cc/designs/index.php`
- `/alpha/sites/cc/admin/design-selection.js`

_Importance: 7 · Confidence: 1_
