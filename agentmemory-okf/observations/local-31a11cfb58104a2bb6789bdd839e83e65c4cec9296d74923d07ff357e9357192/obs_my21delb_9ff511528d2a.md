---
type: CommandRun
title: SSH diagnostic on pve.local for ZFS immutable dirs and Samba fruit
description: Ran remote command via terminal tool; task_id local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
resource: agentmemory://observation/obs_my21delb_9ff511528d2a
tags: ["ZFS immutable directories", "lsattr", "Samba fruit vfs module", "user.protected extended attribute", "ディレクトリの不変属性", "commandrun"]
timestamp: 2026-12-24T20:50:46.943052+00:00
source: agentmemory
session_id: local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
importance: 5
confidence: 1
---
# Summary

Ran a remote diagnostic over SSH on pve.local to investigate ZFS history, immutable directory attributes under /alpha/media/itunes/Music, Samba fruit module strings for "protected", and scripts referencing user.protected. The investigation identified 69 immutable directories at nesting depth 7 but found no references to user.protected or protected in Samba fruit or local scripts, suggesting the immutability may be managed elsewhere or not tied to Samba's fruit vfs module.

## Facts
- Executed ssh -o ConnectTimeout=8 root@pve.local with a multi-part inspection script
- Command completed successfully: exit_code 0, duration 25544 ms, no error
- zfs history on /alpha returned no output
- Found 20 immutable directories under /alpha/media/itunes/Music, including 5th, Susan, 2, 4, Evanescence, Compilations, Sandy, Diddy, Crosby, Bari, Stevie, Tim, Talay, Toby, Graham, Barenaked, Lighthouse, 5,, Willie, Blue
- 69 immutable directories exist at depth level 7 relative to Music root
- strings grep for "protected" in /usr/lib/x86_64-linux-gnu/samba/vfs/fruit.so returned no matches
- grep -rIl for "user.protected" in /usr/local /home/davec/bin /home/davec/.hermes /root/bin /etc/cron* returned no matches

## Concepts
- ZFS immutable directories
- lsattr
- Samba fruit vfs module
- user.protected extended attribute
- ディレクトリの不変属性

## Files
- `/alpha/media/itunes/Music`
- `/usr/lib/x86_64-linux-gnu/samba/vfs/fruit.so`
- `/usr/local`
- `/home/davec/bin`
- `/home/davec/.hermes`
- `/root/bin`
- `/etc/cron*`

_Importance: 5 · Confidence: 1_
