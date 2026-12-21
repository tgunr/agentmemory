---
type: CommandRun
title: Cloned PrusaSlicer repo with sparse checkout
description: Downloaded src/libslic3r and src/slic3r-domain into /private/tmp/PS
resource: agentmemory://observation/obs_mupoc2bg_707b29efd81f
tags: ["git sparse checkout", "shallow clone", "PrusaSlicer", "commandrun"]
timestamp: 2026-10-01T15:13:28.249454+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

The terminal cloned the PrusaSlicer GitHub repository using a shallow sparse clone, then limited the checkout to src/libslic3r and src/slic3r-domain directories. The operation succeeded in /private/tmp/PS despite a security scan flagging the URL, schemeless URL, and recursive delete, which was auto-approved.

## Facts
- Executed git clone --depth 1 --filter=blob:none --sparse https://github.com/prusa3d/PrusaSlicer.git PS
- Ran git sparse-checkout set src/libslic3r src/slic3r-domain
- Command completed with exit code 0; working directory /private/tmp/PS
- Security scan flagged MEDIUM for URL raw IP address (0.0.0.1), schemeless URL in sink context, and recursive delete; auto-approved

## Concepts
- git sparse checkout
- shallow clone
- PrusaSlicer

## Files
- `/private/tmp/PS/src/libslic3r`
- `/private/tmp/PS/src/slic3r-domain`

_Importance: 5 · Confidence: 1_
