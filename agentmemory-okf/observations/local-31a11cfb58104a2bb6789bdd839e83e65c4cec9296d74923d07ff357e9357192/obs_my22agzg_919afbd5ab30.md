---
type: CommandRun
title: SSH Samba VFS fruit/streams_xattr inspection on pve.local
description: Diagnostic check for user.protected xattr and macOS-related symbols in Samba binaries
resource: agentmemory://observation/obs_my22agzg_919afbd5ab30
tags: ["Samba VFS modules", "fruit.so", "streams_xattr", "extended attributes", "macOS AFP emulation", "user.DosStream", "commandrun"]
timestamp: 2026-12-24T21:16:29.692829+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 5
confidence: 1
---
# Summary

An SSH command to pve.local inspected Samba VFS modules to locate "user.protected" extended attribute handling and macOS-related symbols. It found no user.protected references in the Samba libraries or binaries, confirmed Samba 4.22.11 on Debian, and identified "share_mode_do_locked_brl" in fruit.so plus "user.DosStream." in streams_xattr.so, which are relevant to macOS ACL and stream attribute handling.

## Facts
- Ran via SSH as root@pve.local; duration 7706ms, exit code 0, no error
- No matches for "user.protected" in /usr/lib/x86_64-linux-gnu/samba/ or /usr/sbin/
- Samba version: 4.22.11-Debian-4.22.11+dfsg-0+deb13u1
- fruit.so contains symbol "share_mode_do_locked_brl"
- streams_xattr.so contains xattr prefix "user.DosStream."
- No OSX/locked/protected strings surfaced from fruit.so in the displayed output

## Concepts
- Samba VFS modules
- fruit.so
- streams_xattr
- extended attributes
- macOS AFP emulation
- user.DosStream

## Files
- `/usr/lib/x86_64-linux-gnu/samba/vfs/fruit.so`
- `/usr/lib/x86_64-linux-gnu/samba/vfs/streams_xattr.so`

_Importance: 5 · Confidence: 1_
