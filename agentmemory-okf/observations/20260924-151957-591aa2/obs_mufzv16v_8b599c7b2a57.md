---
type: CommandRun
title: Verify SSH daemon binaries exist
description: Checked /usr/sbin/sshd and /usr/libexec/sshd-session
resource: agentmemory://observation/obs_mufzv16v_8b599c7b2a57
tags: ["sshd", "SSH server binaries", "executable file verification", "commandrun"]
timestamp: 2026-09-24T20:38:27.269533+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 1
confidence: 1
---
# Summary

The command confirmed both SSH server-related binaries are present and executable. This is useful for verifying the SSH service components are installed on the system.

## Facts
- /usr/sbin/sshd exists, is executable, owned by root:wheel, size 794224 bytes, dated Sep 3 05:34.
- /usr/libexec/sshd-session exists, is executable, owned by root:wheel, size 1499104 bytes, dated Sep 3 05:34.
- Command exit code was 0 and no error was returned.

## Concepts
- sshd
- SSH server binaries
- executable file verification

## Files
- `/usr/sbin/sshd`
- `/usr/libexec/sshd-session`

_Importance: 1 · Confidence: 1_
