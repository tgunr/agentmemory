---
type: decision
title: Investigation: Finder-tagged file exclusion logic
description: Analysis of render_panels.py and manifest staleness
resource: agentmemory://observation/obs_mxnqr6wz_fb21bed972c3
tags: ["metadata exclusion", "os.getxattr", "stale manifest", "Finder tags", "Samba/CIFS sidecar names", "decision"]
timestamp: 2026-12-14T20:44:47.939094+00:00
source: agentmemory
session_id: local-1465e860f68fdbed47b59e14a644df6c4b437e8ce3cdefca0df0bc216ccd4ddc
importance: 5
confidence: 1
---
# Summary

The investigation determined that the rendering engine was already correctly implementing tag-based exclusions, but a stale manifest caused incorrect display. Verifying the service and manifest update resolved the discrepancy, confirming no code changes were necessary in the renderer or the frontend.

## Facts
- render_panels.py on pve already excludes files with "exclude" or "gray" tags using os.getxattr.
- The issue was caused by a stale manifest; the 14:00 manifest incorrectly included a file tagged "Gray".
- Restarting panelrender.service corrected the item count from 228 to 227 and pruned the thumbnail.
- The site's index.php correctly relies on the manifest and requires no changes.
- The task fork path /Users/davec/Desktop/DXF/imgtagplus-fork is invalid; the actual repo is /Users/davec/Desktop/DXF/imgtagplus.

## Concepts
- metadata exclusion
- os.getxattr
- stale manifest
- Finder tags
- Samba/CIFS sidecar names

## Files
- `render_panels.py`
- `/Volumes/alpha/sites/cc/designs/index.php`

_Importance: 5 · Confidence: 1_
