---
type: CommandRun
title: Remote tag scanning via SSH
description: Executing Python script on remote host to identify files with specific UserTags
resource: agentmemory://observation/obs_mxnqgyoa_7c428f3e0ea7
tags: ["extended file attributes", "xattr", "plistlib", "remote execution", "metadata scanning", "commandrun"]
timestamp: 2026-12-14T20:36:50.698556+00:00
source: agentmemory
session_id: local-1465e860f68fdbed47b59e14a644df6c4b437e8ce3cdefca0df0bc216ccd4ddc
importance: 5
confidence: 1
---
# Summary

A Python script was deployed to a remote server to scan design assets for specific metadata tags. The script identifies files marked for exclusion or categorized as "gray" using extended file attributes and plist parsing.

## Facts
- Target directory: /beta/design/Laser/Panels/Categories
- Script scans extended attributes (xattr) for "UserTags"
- Filters for "gray" or "exclude" tags within plist-encoded metadata
- Supported file extensions: .dxf, .svg, .png, .jpg, .jpeg, .bmp, .webp
- Command running on remote host 10.1.2.1 via SSH

## Concepts
- extended file attributes
- xattr
- plistlib
- remote execution
- metadata scanning

## Files
- `/beta/design/Laser/Panels/Categories`
- `/tmp/scan_tags.py`

_Importance: 5 · Confidence: 1_
