---
type: FileRead
title: Viewed skill: samba-mount-access
description: Samba mount access constraints and workarounds for Hermes agent
resource: agentmemory://observation/obs_mxyjytc4_d18400124da0
tags: ["Samba mounts", "TCC sandbox", "SSH backend write block", "macOS filesystem volumes", "local-stage+rsync", "fileread"]
timestamp: 2026-12-22T10:20:14.212203+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 6
confidence: 1
---
# Summary

Inspected the samba-mount-access skill to understand mount layout and write constraints. The agent's SSH backend is TCC-blocked from writing to all /Volumes mounts, so mutations should be done via SSH to the serving server's native filesystem when possible. Content was truncated, so auto-mount replication details remain unread.

## Facts
- Skill "samba-mount-access" v1.0.0 by hermes-curator, MIT; tags samba, mount, macos, tcc, ssh-backend, filesystem, volumes
- Related skills: macos-computer-use, project-new
- Four mounts: /Volumes/work is local 4TB SSD (fast, writable); /Volumes/davec is Samba home share; /Volumes/projects is Samba where projects live; /Volumes/AI is Samba share //davec@SAMBA/ai (host literally SAMBA)
- SSH terminal backend cannot write to Samba mounts or even local /Volumes/Work; TCC sandbox denies backend process (EPERM "Operation not permitted"), distinct from share perm EACCES "Permission denied"
- Backend reads of /Volumes/* work; only writes are blocked
- Preferred fix: if share served by SSH-reachable server, SSH in and mutate native filesystem (e.g. ssh pve.local); dramatically faster/more reliable than GUI-osascript workaround
- SwiftPM builds on /Volumes/davec need --build-path /tmp to dodge rename-File-exists Samba bug
- /Volumes/AI direct rsync from SSH backend succeeded; not blanket TCC-blocked, test real write before guish.sh
- Skill content was truncated in tool output; auto-mount replication details not captured

## Concepts
- Samba mounts
- TCC sandbox
- SSH backend write block
- macOS filesystem volumes
- local-stage+rsync

## Files
- `skill:samba-mount-access`

_Importance: 6 · Confidence: 1_
