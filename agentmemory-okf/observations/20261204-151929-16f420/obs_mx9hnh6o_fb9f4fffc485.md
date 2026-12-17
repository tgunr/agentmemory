---
type: CommandRun
title: Remote SSH Metadata Extraction
description: Scanning file system for macOS extended attributes (user tags)
resource: agentmemory://observation/obs_mx9hnh6o_fb9f4fffc485
tags: ["macOS extended attributes", "xattr", "plistlib", "metadata scraping", "kMDItemUserTags", "commandrun"]
timestamp: 2026-12-04T21:21:11.616574+00:00
source: agentmemory
session_id: 20261204_151929_16f420
importance: 5
confidence: 1
---
# Summary

A Python script was executed remotely via SSH to parse macOS metadata tags (plist format) stored in extended attributes. The scan identified specific file tags within the Laser Panels directory to categorize design assets.

## Facts
- Command executed via SSH on root@10.1.2.1
- Scanned directory: /beta/design/Laser/Panels/Categories
- Targeted extended attribute: user.DosStream.com.apple.metadata:_kMDItemUserTags:$DATA
- Found 5 tagged files with tags: horizontal, panel, wave, exclude, Gray\n1

## Concepts
- macOS extended attributes
- xattr
- plistlib
- metadata scraping
- kMDItemUserTags

## Files
- `/beta/design/Laser/Panels/Categories`

_Importance: 5 · Confidence: 1_
