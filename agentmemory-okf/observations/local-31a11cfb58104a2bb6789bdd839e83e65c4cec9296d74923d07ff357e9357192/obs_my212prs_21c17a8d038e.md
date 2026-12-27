---
type: CommandRun
title: SSH xattr inventory and /alpha ownership listing on pve.local
description: Terminal command run via SSH as root, duration 1353ms, exit code 0
resource: agentmemory://observation/obs_my212prs_21c17a8d038e
tags: ["extended attributes (xattr)", "Linux file ownership and permissions", "macOS quarantine and resource forks", "Samba DOS attributes", "commandrun"]
timestamp: 2026-12-24T20:42:28.216972+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 5
confidence: 1
---
# Summary

Ran an SSH command on pve.local to inventory extended attributes across the iTunes media tree and list top-level ownership under /alpha. The results show a mix of Windows/DOS compatibility attributes (DOSATTRIB, SAMBA_PAI) and macOS-specific attributes (quarantine, AFP_AfpInfo, protected), indicating cross-platform file metadata. Ownership on /alpha is mixed, with davec owning most entries but plex and git-admin service accounts owning key media and repository directories.

## Facts
- Scanned /alpha/media/itunes/Music/Media.localized for extended attributes using getfattr
- Found 129 user.DOSATTRIB, 124 user.DosStream.com.apple.quarantine, 71 user.protected, 3 user.SAMBA_PAI, and 2 user.DosStream.AFP_AfpInfo xattrs
- /alpha directory is owned by davec:staff
- media and music subdirectories owned by plex:plex; itunes owned by davec:root; repository owned by git-admin:git-users
- Command output captured as JSON with no errors

## Concepts
- extended attributes (xattr)
- Linux file ownership and permissions
- macOS quarantine and resource forks
- Samba DOS attributes

## Files
- `/alpha/media/itunes/Music/Media.localized`
- `/alpha`

_Importance: 5 · Confidence: 1_
