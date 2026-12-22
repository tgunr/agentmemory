---
type: CommandRun
title: Checked iCloud ubiquitous status of Documents and PDF file
description: Ran ls, mdls, and brctl to inspect file sync attributes on macOS
resource: agentmemory://observation/obs_mxvsge4o_3f0a95a1765d
tags: ["iCloud ubiquitous status", "mdls metadata attributes", "kMDItemIsUbiquitous", "kMDItemIsDownloaded", "brctl command usage", "commandrun"]
timestamp: 2026-12-20T11:54:32.711226+00:00
source: agentmemory
session_id: local-5dc4aa84aed0b7c8c160747b6bd8254024ea06278137ee6a6f3eda5ebcd81af2
importance: 3
confidence: 1
---
# Summary

An investigative terminal command was run to determine whether files in /Users/davec/Documents and a specific PDF are synchronized via iCloud. The mdls queries returned (null) for both kMDItemIsUbiquitous and kMDItemIsDownloaded, indicating no iCloud sync attributes are set. A brctl list call failed because list is not a supported brctl subcommand.

## Facts
- /Users/davec/Documents is a local directory (drwx------@) with kMDItemIsUbiquitous = (null)
- /Users/davec/Documents/Books/ARRL Handbook 2018.pdf has kMDItemIsDownloaded = (null) and kMDItemIsUbiquitous = (null)
- brctl list is not a valid operation; brctl printed usage and exited with code 0
- The command sequence verified neither the Documents folder nor the PDF are marked as iCloud ubiquitous or downloaded

## Concepts
- iCloud ubiquitous status
- mdls metadata attributes
- kMDItemIsUbiquitous
- kMDItemIsDownloaded
- brctl command usage

## Files
- `/Users/davec/Documents`
- `/Users/davec/Documents/Books/ARRL Handbook 2018.pdf`

_Importance: 3 · Confidence: 1_
