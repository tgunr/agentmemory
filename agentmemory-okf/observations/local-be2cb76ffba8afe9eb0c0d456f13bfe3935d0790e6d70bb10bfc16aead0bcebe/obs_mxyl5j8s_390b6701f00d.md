---
type: CommandRun
title: Inspect project directories, disk space, and media permissions
description: Surveyed /home/davec/projects, /home/projects, /alpha mounts
resource: agentmemory://observation/obs_mxyl5j8s_390b6701f00d
tags: ["filesystem survey", "ACL permissions", "disk space", "commandrun"]
timestamp: 2026-12-22T10:53:27.340987+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 2
confidence: 1
---
# Summary

Surveyed the available project directories and storage mounts. The /home/projects volume holds the active project set (CameraGrid, Factor, Leveler, TiltPal, V, voice-translate, VoidBreath) with ample free space, while /alpha/media/newmusic is a davec-owned directory with extended ACLs granting access to groups 544 and 545.

## Facts
- /home/davec/projects contains only an empty Develop subdirectory
- /home/projects contains projects: CameraGrid, Factor, Leveler, TiltPal, V, voice-translate, VoidBreath
- /home/projects filesystem has 3.3T available (1% used)
- /alpha filesystem has 2.3T available (1% used)
- /alpha/media owned by plex:plex; /alpha/media/newmusic owned by davec:davec with ACLs for groups 544 and 545

## Concepts
- filesystem survey
- ACL permissions
- disk space

## Files
- `/alpha/media/newmusic`

_Importance: 2 · Confidence: 1_
