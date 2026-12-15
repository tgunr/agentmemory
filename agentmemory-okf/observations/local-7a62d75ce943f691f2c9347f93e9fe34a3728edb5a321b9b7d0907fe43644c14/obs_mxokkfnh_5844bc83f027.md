---
type: file_edit
title: Update knowledge base for deployment workflows
description: Patching skill management entries for OpenWarp and CarltonCrafted
resource: agentmemory://observation/obs_mxokkfnh_5844bc83f027
tags: ["git synchronization", "deployment workflow", "docroot configuration", "hot-swapping binaries", "file_edit"]
timestamp: 2026-12-15T10:39:21.149733+00:00
source: agentmemory
session_id: local-7a62d75ce943f691f2c9347f93e9fe34a3728edb5a321b9b7d0907fe43644c14
importance: 7
confidence: 1
---
# Summary

Updated the AI's internal knowledge base to include critical deployment procedures. This prevents catastrophic overwrites of uncommitted code during git syncs and corrects misconceptions about the live web root for CarltonCrafted.

## Facts
- OpenWarp: Added specific git synchronization protocols between local (/Users/Desktop/OpenWarp) and server (ssh root@10.1.2.1:/alpha/sources/AI/openwarp) to prevent data loss.
- OpenWarp: Mandated backing up uncommitted changes to /tmp/openwarp-sync-backup.patch before any pull/checkout.
- CarltonCrafted: Corrected documentation regarding live docroot location (/alpha/sites/cc vs /www/html/cc).
- CarltonCrafted: Clarified that the Wall art target is /designs/index.php, not the unlinked wall.html.

## Concepts
- git synchronization
- deployment workflow
- docroot configuration
- hot-swapping binaries

## Files
- `openwarp-providers`
- `carltoncrafted-website`

_Importance: 7 · Confidence: 1_
