---
type: CommandRun
title: Inspect Samba config on 10.1.2.1
description: Remote SSH check of /etc/samba/smb.conf and backup diff
resource: agentmemory://observation/obs_mw7xsdnn_89740fbb129a
tags: ["Samba", "smb.conf", "AppleDouble veto", "share configuration", "commandrun"]
timestamp: 2026-11-08T14:37:39.486783+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 3
confidence: 1
---
# Summary

A remote SSH inspection checked Samba's smb.conf for AppleDouble veto settings and compared it with a backup. The current config matches the 2026-11-08 08:01 backup and the [design] share retains broad 0777 masking and guest access.

## Facts
- Ran a remote SSH command to root@10.1.2.1 with timeout 30, BatchMode=yes, and ConnectTimeout=5; exit code was 0.
- grep of /etc/samba/smb.conf for hide dot, hide special, and veto returned only fruit:veto_appledouble = no at lines 54, 234, and 267; no hide dot or hide special matches were shown.
- /etc/samba/smb.conf is identical to /etc/samba/smb.conf.hermes-bak-20261108-0801; diff reported IDENTICAL.
- [design] has path=/beta/design, writable=yes, browseable=yes, commented spotlight=yes, force user and force group=davec, create mask/directory mask/force create mode/force directory mode=0777, inherit permissions=yes, inherit acls=yes, guest ok=yes, followed by [beta-clones].

## Concepts
- Samba
- smb.conf
- AppleDouble veto
- share configuration

## Files
- `/etc/samba/smb.conf`
- `/etc/samba/smb.conf.hermes-bak-20261108-0801`

_Importance: 3 · Confidence: 1_
