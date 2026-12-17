---
type: CommandRun
title: Remote Samba configuration revert and hypothesis testing
description: Reverting smb.conf and testing extended attributes (xattr) via SSH
resource: agentmemory://observation/obs_mw7ws9ak_fd3eda507f7a
tags: ["Samba configuration", "extended attributes", "xattr", "DOSATTRIB", "systemctl", "commandrun"]
timestamp: 2026-11-08T14:09:34.205173+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 6
confidence: 1
---
# Summary

The command reverted a Samba configuration change related to a "veto experiment" by restoring a backup file and restarting the service. It then performed a hypothesis test by creating a directory structure to verify the handling of files with macOS-style extended attributes (DOSATTRIB).

## Facts
- Restored /etc/samba/smb.conf from backup: /etc/samba/smb.conf.hermes-bak-20261108-0801
- Restarted smbd service; service is active
- Confirmed "veto files" configuration count is 0
- Created test directory /beta/design/.hermes-streamtest
- Detected DOSATTRIB extended attribute on b_withattr.txt: user.DOSATTRIB=0sAAAFAAUAAAARAAAAIAAAACOiLGLTbt0B
- Set ownership of test directory to user davec:davec

## Concepts
- Samba configuration
- extended attributes
- xattr
- DOSATTRIB
- systemctl

## Files
- `/etc/samba/smb.conf`
- `/etc/samba/smb.conf.hermes-bak-20261108-0801`
- `/beta/design/.hermes-streamtest/a_plain.txt`
- `/beta/design/.hermes-streamtest/b_withattr.txt`

_Importance: 6 · Confidence: 1_
