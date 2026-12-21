---
type: FileRead
title: Viewed samba-mount-access skill reference
description: references/auto-mount.md - Samba auto-mount replication guide for macOS
resource: agentmemory://observation/obs_mu765tiy_a515a698e26c
tags: ["Samba auto-mount", "macOS LaunchAgents", "mount_smbfs", "keychain internet-password", "fileread"]
timestamp: 2026-09-18T16:24:52.663628+00:00
source: agentmemory
session_id: 20260918_095309_b0b531
importance: 4
confidence: 1
---
# Summary

Viewed the samba-mount-access skill reference which documents replicating Samba auto-mount across Macs by copying an existing working Mac's mechanism. The guide covers shell script, LaunchAgent plist, symlinks, keychain replication, bounded retry loops, GUI-domain launchctl management, and proper mount verification via mount table rather than /Volumes directory listing.

## Facts
- Skill name: samba-mount-access
- File: references/auto-mount.md
- Source path: /Users/davec/.hermes/skills/macos/samba-mount-access/references/auto-mount.md
- Copy ~/bin/mount-samba-shares.sh, ~/Library/LaunchAgents/com.user.mount-samba-shares.plist, sources symlink, and login-keychain internet-password item (service = SMB server name)
- mount_smbfs requires passwordless sudo; plist ProgramArguments must point to copied script path
- Use launchctl bootout/bootstrap/kickstart in gui domain; first GUI run needs user to click Always Allow on SecurityAgent dialog
- Verify with mount | grep smbfs and real ls through symlink; never trust ls /Volumes/
- Bound all wait/retry loops; unbounded waits hang the agent forever on name resolution failure

## Concepts
- Samba auto-mount
- macOS LaunchAgents
- mount_smbfs
- keychain internet-password

## Files
- `references/auto-mount.md`

_Importance: 4 · Confidence: 1_
