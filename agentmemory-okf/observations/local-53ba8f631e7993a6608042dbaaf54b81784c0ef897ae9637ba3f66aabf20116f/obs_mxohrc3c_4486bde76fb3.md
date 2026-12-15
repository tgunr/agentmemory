---
type: CommandRun
title: Disk Usage Audit
description: Scanning standard user directories and Library folder
resource: agentmemory://observation/obs_mxohrc3c_4486bde76fb3
tags: ["disk usage", "du", "symlinks", "cloud storage paths", "commandrun"]
timestamp: 2026-12-15T09:20:44.280183+00:00
source: agentmemory
session_id: local-53ba8f631e7993a6608042dbaaf54b81784c0ef897ae9637ba3f66aabf20116f
importance: 2
confidence: 1
---
# Summary

The agent executed a shell script to profile disk usage across standard user directories. This helps identify large files or directories to manage workspace constraints, though the Library scan failed to complete within the timeout.

## Facts
- Desktop is the largest directory at 146G
- Downloads contains 22G
- Dropbox, Google Drive, and iCloud are symlinked to ~/Library/CloudStorage/ or ~/Library/Mobile Documents/
- The ~/Library directory scan timed out after 120 seconds

## Concepts
- disk usage
- du
- symlinks
- cloud storage paths

_Importance: 2 · Confidence: 1_
