---
type: CommandRun
title: Cross-tabbed immutable and protected attributes on iTunes Music dirs via SSH
description: Ran on root@pve.local targeting /alpha/media/itunes/Music/Media.localized
resource: agentmemory://observation/obs_my21qs1a_cf4d4ec770ea
tags: ["lsattr", "getfattr", "extended attributes", "imutable flag", "user.protected", "SSH", "commandrun"]
timestamp: 2026-12-24T21:01:10.894320+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 4
confidence: 1
---
# Summary

A terminal command was run over SSH to pve.local to cross-tabulate directory attributes in the iTunes Media library. It checked each directory for the immutable filesystem attribute (lsattr) and the user.protected extended attribute (getfattr). The results show 69 directories carry both immutable and protected flags, while the remainder have neither or only protected.

## Facts
- Command executed over SSH with 10s connect timeout
- 39 directories: immutable=no, protected=none
- 99 directories: immutable=no, protected=true
- 69 directories: immutable=yes, protected=true
- Sample immutable dirs include ./Music/U2, ./Music/Coldplay, ./Music/Fleetwood Mac, ./Music/!New, and others
- Exit code 0, duration 2329ms

## Concepts
- lsattr
- getfattr
- extended attributes
- imutable flag
- user.protected
- SSH

## Files
- `/alpha/media/itunes/Music/Media.localized`

_Importance: 4 · Confidence: 1_
