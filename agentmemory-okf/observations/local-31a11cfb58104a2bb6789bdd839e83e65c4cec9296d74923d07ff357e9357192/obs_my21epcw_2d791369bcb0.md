---
type: CommandRun
title: SSH file permission and attribute audit on Media.localized
description: Ran as root on pve.local targeting /alpha/media/itunes/Music/Media.localized
resource: agentmemory://observation/obs_my21epcw_2d791369bcb0
tags: ["file permissions", "extended attributes", "immutable flag", "lsattr", "getfattr", "SSH", "filesystem audit", "commandrun"]
timestamp: 2026-12-24T20:51:47.552924+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 4
confidence: 1
---
# Summary

A reconnaissance command audited filesystem modes, immutable flags, extended attributes, and ACLs on the iTunes Media.localized directory. Results show nearly all entries are world-readable/executable, 69 directories carry the immutable attribute, and 751 files are tagged with user.protected, indicating a protected or locked-down media library configuration.

## Facts
- Command executed via SSH to root@pve.local with ConnectTimeout=8
- 1224 total entries under Media.localized
- Mode distribution: 751 files at 775, 264 files at 745, 167 dirs at 2775, 39 dirs at 755, 2 files at 755, 1 dir at 7775
- Zero entries missing other-read (files) or other-rx (directories)
- 69 immutable directories (lsattr 'i' flag)
- 751 files have the user.protected extended attribute
- No ACL entries reported; exit code 0, duration 1643ms

## Concepts
- file permissions
- extended attributes
- immutable flag
- lsattr
- getfattr
- SSH
- filesystem audit

## Files
- `/alpha/media/itunes/Music/Media.localized`

_Importance: 4 · Confidence: 1_
