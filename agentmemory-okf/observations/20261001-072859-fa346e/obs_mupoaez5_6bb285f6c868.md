---
type: CommandRun
title: Cloned PrusaSlicer wiki repository locally
description: GitHub wiki API 404'd; git clone of .wiki repo succeeded
resource: agentmemory://observation/obs_mupoaez5_6bb285f6c868
tags: ["PrusaSlicer wiki", "PrusaSlicer macro language", "git clone wiki", "commandrun"]
timestamp: 2026-10-01T15:12:11.339876+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

The GitHub REST API for wiki pages is unavailable (404), but the wiki repository itself clones fine via git. The cloned wiki includes a "PrusaSlicer-Macro-Language.md" page among others, which is the relevant reference for macro language syntax.

## Facts
- GitHub API endpoint for wiki pages returned 404 "Not Found"
- Git clone of https://github.com/prusa3d/PrusaSlicer.wiki.git succeeded with --depth 1
- Cloned into /tmp/pswiki
- Wiki contains 8 markdown pages: Home, Frequently-Asked-Questions-(FAQ), Known-Issues-and-Solutions, PrusaSlicer-Macro-Language, Vendor-bundles-and-updating-process, Fix-for-Error-Connecting-to-OctoPrint-Over-HTTPS-in-PrusaSlicer-(Error-60)-On-Linux, Enabling-crashdump-collection-on-Windows, _Footer

## Concepts
- PrusaSlicer wiki
- PrusaSlicer macro language
- git clone wiki

## Files
- `/tmp/pswiki`

_Importance: 4 · Confidence: 1_
