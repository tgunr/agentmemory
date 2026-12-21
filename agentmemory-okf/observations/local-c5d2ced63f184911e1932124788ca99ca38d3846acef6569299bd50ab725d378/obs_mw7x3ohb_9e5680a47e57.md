---
type: CommandRun
title: SMB deletion failed client-side; server files intact
description: Terminal check of SMB deletes against remote host 10.1.2.1
resource: agentmemory://observation/obs_mw7x3ohb_9e5680a47e57
tags: ["SMBFS mounts", "macOS /Volumes volumes", "SSH remote directory listing", "file deletion", "Resource temporarily unavailable", "remote file verification", "commandrun"]
timestamp: 2026-11-08T14:18:27.112237+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 4
confidence: 1
---
# Summary

A terminal test attempted to delete a_plain.txt and b_withattr.txt on the SMB volume /Volumes/design/.hermes-streamtest, but client-side ls and rm both failed with Resource temporarily unavailable and exit 1. SSH listing of the server directory /beta/design/.hermes-streamtest confirmed both files still exist. The command completed with exit 0 and was auto-approved despite a delete-in-root-path flag.

## Facts
- mount | grep -c smbfs returned 10, indicating 10 smbfs mounts detected.
- ls -l@ /Volumes/design/.hermes-streamtest failed with Resource temporarily unavailable.
- rm -v on /Volumes/design/.hermes-streamtest/a_plain.txt and /Volumes/design/.hermes-streamtest/b_withattr.txt both failed with Resource temporarily unavailable; a exit=1 and b exit=1.
- SSH listing of root@10.1.2.1:/beta/design/.hermes-streamtest succeeded and showed a_plain.txt (3 bytes, davec:davec, Nov 8 08:09) and b_withattr.txt (6148 bytes, davec:davec, Nov 7 10:16).
- Remote files remained after the attempted deletions; the terminal command overall exited 0 and the delete-in-root-path flag was auto-approved by smart approval.

## Concepts
- SMBFS mounts
- macOS /Volumes volumes
- SSH remote directory listing
- file deletion
- Resource temporarily unavailable
- remote file verification

## Files
- `/Volumes/design/.hermes-streamtest/a_plain.txt`
- `/Volumes/design/.hermes-streamtest/b_withattr.txt`
- `/beta/design/.hermes-streamtest/a_plain.txt`
- `/beta/design/.hermes-streamtest/b_withattr.txt`

_Importance: 4 · Confidence: 1_
