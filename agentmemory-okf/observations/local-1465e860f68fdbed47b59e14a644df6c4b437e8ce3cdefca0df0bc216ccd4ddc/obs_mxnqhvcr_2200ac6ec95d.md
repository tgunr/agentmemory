---
type: CommandRun
title: Inspect extended file attributes
description: Checking xattrs on DXF and BMP files in design directories
resource: agentmemory://observation/obs_mxnqhvcr_2200ac6ec95d
tags: ["extended file attributes", "xattr", "macOS metadata", "com.apple.metadata", "commandrun"]
timestamp: 2026-12-14T20:37:33.051919+00:00
source: agentmemory
session_id: local-1465e860f68fdbed47b59e14a644df6c4b437e8ce3cdefca0df0bc216ccd4ddc
importance: 3
confidence: 0.9
---
# Summary

The user executed a compound shell command to inspect extended attributes (xattr) on specific design files. This was done to understand the metadata presence (like FinderInfo or UserTags) on files in the Laser design directories.

## Facts
- /Volumes/beta/design/Laser/Panels/Categories/Art_Nouveau/1149.dxf has com.apple.provenance attribute.
- /Volumes/beta/design/Laser/Panels/Categories/Flow/Flow Aspire.bmp has com.apple.FinderInfo and com.apple.metadata:_kMDItemUserTags attributes.

## Concepts
- extended file attributes
- xattr
- macOS metadata
- com.apple.metadata

## Files
- `/Volumes/beta/design/Laser/Panels/Categories/Art_Nouveau/1149.dxf`
- `/Volumes/beta/design/Laser/Panels/Categories/Flow/Flow Aspire.bmp`

_Importance: 3 · Confidence: 0.9_
