---
type: CommandRun
title: PVE NFS share ACL and write permission diagnostic
description: SSH command executed on pve.local as root to investigate iTunes Media directory access
resource: agentmemory://observation/obs_my212ce0_e104cffdb393
tags: ["NFS permissions", "ACL diagnosis", "getfacl", "extended attributes", "user write access testing", "commandrun"]
timestamp: 2026-12-24T20:42:10.872849+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 5
confidence: 1
---
# Summary

A diagnostic SSH command was executed on pve.local as root to investigate NFS share permission issues affecting user davec's write access to the iTunes Media directory. ACL listings showed directories owned by plex:plex with restrictive group/other permissions, and the davec user was confirmed unable to create files in both the "5th Dimension" subdirectory and the Media.localized root. Extended attributes including user.protected="true" and a macOS quarantine attribute were found on the 5th Dimension directory.

## Facts
- getfacl available at /usr/bin/getfacl; nfs4_getfacl not found
- Media.localized: owner plex:plex, mode rwxr-xr-x
- Music: owner plex:plex, mode rwxrwxr-x, flags sst
- 5th Dimension: owner plex:plex, mode rwxrwxr-x, flags -s- (setgid)
- xattr user.protected="true" set on 5th Dimension directory
- xattr user.DosStream.com.apple.quarantine present from com.apple.Music
- user davec cannot write to 5th Dimension (Operation not permitted)
- user davec cannot write to Media.localized root (Permission denied)

## Concepts
- NFS permissions
- ACL diagnosis
- getfacl
- extended attributes
- user write access testing

## Files
- `/alpha/media/itunes/Music/Media.localized`
- `/alpha/media/itunes/Music/Media.localized/Music`
- `/alpha/media/itunes/Music/Media.localized/Music/5th Dimension`
- `/alpha/media/itunes/Music/Media.localized/Apple Music`

_Importance: 5 · Confidence: 1_
