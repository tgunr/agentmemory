---
type: Observation
title: Skill samba-mount-access patched: root cause changed to server-side fd exhaustion
description: post_tool_call hook for skill_manage
resource: agentmemory://observation/obs_mw7ydcvm_3c5cf0ca663c
tags: ["Samba SMB mount troubleshooting", "smbd file descriptor exhaustion", "NT_STATUS_INSUFFICIENT_RESOURCES macOS EAGAIN", "smb.conf max open files LimitNOFILE testparm", "サーバ側 fd 枯渇による SMB 削除失敗", "observation"]
timestamp: 2026-11-08T14:53:58.254362+00:00
source: agentmemory
session_id: local-c5d2ced63f184911e1932124788ca99ca38d3846acef6569299bd50ab725d378
importance: 5
confidence: 1
---
# Summary

A skill_manage patch replaced the root-cause explanation in the samba-mount-access skill. The previous version claimed the issue was client-side (macOS dentry caching on .DS_Store). The revised version attributes it to server-side smbd fd exhaustion hitting the default 16384 open-file limit, causing NT_STATUS_INSUFFICIENT_RESOURCES that macOS translates to EAGAIN and silent delete no-ops. The patch includes diagnostic commands, remediation steps (kill worker, raise limits, restart), and warnings about smb.conf restart semantics and client session disruption.

## Facts
- Skill name: samba-mount-access
- Action: patch, result: success, 1 operation applied
- Old content blamed client-side macOS dentry issues with .DS_Store causing silent unlink no-ops over SMB
- New content identifies server-side smbd file descriptor exhaustion (default max open files 16384) as root cause, producing NT_STATUS_INSUFFICIENT_RESOURCES mapped to macOS EAGAIN
- Diagnostic: pgrep smbd + /proc/$p/fd counts, log grep for NT_STATUS_ entries
- Fix: kill hogging smbd worker, set max open files = 65536 in [global], systemd LimitNOFILE=262144, restart smbd
- Symptom: EAGAIN on every path including fresh mkdir; smbstatus -b shows session alive; server-side rm works instantly
- Two restart traps: config changes only apply on smbd restart (diff smb.conf vs testparm -sv), and restart drops all client sessions requiring remount via mount_smbfs
- file_path in output is null (skill knowledge update, not a filesystem file)

## Concepts
- Samba SMB mount troubleshooting
- smbd file descriptor exhaustion
- NT_STATUS_INSUFFICIENT_RESOURCES macOS EAGAIN
- smb.conf max open files LimitNOFILE testparm
- サーバ側 fd 枯渇による SMB 削除失敗

## Files
- `skill:samba-mount-access`

_Importance: 5 · Confidence: 1_
