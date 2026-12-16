---
type: CommandRun
title: Search for cc_admin_designs_root function
description: Copying admin-lib.php to merged version and searching for design root logic
resource: agentmemory://observation/obs_mxoobs6b_3b2149966b46
tags: ["PHP function definition", "environment variable configuration", "file merging", "commandrun"]
timestamp: 2026-12-15T12:24:35.939264+00:00
source: agentmemory
session_id: local-f21014902582909c1db11a9ccf911e44f682b330d6786b66039e9d3ba6c61261
importance: 4
confidence: 1
---
# Summary

The user backed up the admin library to a merged file and searched for the cc_admin_designs_root function definition. This helps identify how the design root path is determined within the system.

## Facts
- Created a copy of work/sibling-live/admin-lib.php at work/admin-lib-merged.php
- Function cc_admin_designs_root() starts on line 470
- Function checks for CC_DESIGNS_ROOT environment variable
- Default fallback path is '/beta/design/Laser/Panels/Categories'

## Concepts
- PHP function definition
- environment variable configuration
- file merging

## Files
- `work/sibling-live/admin-lib.php`
- `work/admin-lib-merged.php`

_Importance: 4 · Confidence: 1_
