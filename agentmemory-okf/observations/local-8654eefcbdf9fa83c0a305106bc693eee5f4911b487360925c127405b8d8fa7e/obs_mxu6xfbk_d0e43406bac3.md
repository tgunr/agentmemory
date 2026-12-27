---
type: discovery
title: Filesystem layout: /home/davec/data symlink to ZFS /alpha/data
description: Confirmed mount points and agentmemory directory contents
resource: agentmemory://observation/obs_mxu6xfbk_d0e43406bac3
tags: ["ZFS mount", "symlink", "filesystem layout", "discovery"]
timestamp: 2026-12-19T09:04:09.680356+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 3
confidence: 1
---
# Summary

Investigated the filesystem layout to understand where agentmemory data lives. /home/davec/data is a symlink to a ZFS dataset at /alpha/data, and the agentmemory subdirectory sits on its own ZFS mount. The directory contains a nohup log file plus compose and compose-state subdirectories.

## Facts
- /home/davec/data is a symlink to /alpha/data
- Both /alpha/data and /alpha/data/agentmemory are ZFS mounts with rw,noatime,xattr,posixacl,caseinsensitive options
- /home/davec/data/agentmemory contains: agentmemory.nohup, compose/, compose-state/
- agentmemory.nohup is 1481 bytes, dated May 19 2026
- compose and compose-state directories have restricted permissions (drwx------)

## Concepts
- ZFS mount
- symlink
- filesystem layout

## Files
- `/home/davec/data/agentmemory`

_Importance: 3 · Confidence: 1_
