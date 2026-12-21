---
type: FileRead
title: Samba write workaround for Hermes SSH terminal on macOS
description: skill_view for hermes-ssh-terminal reading references/samba-write-workaround.md
resource: agentmemory://observation/obs_mufzysf6_240d6013b57a
tags: ["Hermes SSH terminal", "Samba mount write workaround", "TCC security context", "AppleScript iTerm", "cross-volume mv", "Full Disk Access", "fileread"]
timestamp: 2026-09-24T20:41:22.526483+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 3
confidence: 1
---
# Summary

The skill_view tool retrieved the samba-write-workaround.md reference for the hermes-ssh-terminal skill. It explains why Samba writes fail from the in-chat Hermes terminal (separate TCC context for sshd) and prescribes routing writes through a GUI iTerm session via AppleScript, verifying via /tmp, and avoiding cross-volume mv from SSH to prevent data loss.

## Facts
- Hermes SSH terminal runs as sshd-session child (davec@notty) in a separate TCC security context from GUI apps
- Samba mount reads work from the SSH backend but writes fail with "Operation not permitted"; GUI Terminal Full Disk Access does not propagate to sshd children
- Fix: push write commands into a running GUI iTerm session via osascript AppleScript; iTerm is preferred over Terminal
- Verification: SSH backend can read /tmp, so redirect GUI command output to /tmp and cat it from the in-chat terminal
- Cross-volume mv from the SSH backend can delete the source and leave a nested/incomplete destination; run such moves via GUI session then flatten and verify
- Recovery: locate missing data from GUI session with find, as data usually survived on the mount

## Concepts
- Hermes SSH terminal
- Samba mount write workaround
- TCC security context
- AppleScript iTerm
- cross-volume mv
- Full Disk Access

## Files
- `references/samba-write-workaround.md`

_Importance: 3 · Confidence: 1_
