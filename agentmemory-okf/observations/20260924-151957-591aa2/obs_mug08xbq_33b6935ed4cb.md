---
type: CommandRun
title: Verified code signing of macOS sshd-session binary
description: Ran codesign -dv on /usr/libexec/sshd-session to inspect signing identity
resource: agentmemory://observation/obs_mug08xbq_33b6935ed4cb
tags: ["macOS code signing", "codesign", "Mach-O binary", "sshd-session", "commandrun"]
timestamp: 2026-09-24T20:49:15.442976+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 3
confidence: 1
---
# Summary

Ran codesign -dv to display the code signature of /usr/libexec/sshd-session. The binary is a Mach-O universal executable signed by Apple (TeamIdentifier not set) with Runtime Version 27.0.0, signed on Aug 8, 2026. No sealed resources are present and internal requirements count is 1.

## Facts
- Executable path: /usr/libexec/sshd-session
- Identifier: com.apple.sshd-session
- Format: Mach-O universal (arm64e arm64e.x1)
- Signed Time: Aug 8, 2026 at 18:52:58
- Runtime Version: 27.0.0
- TeamIdentifier: not set
- Sealed Resources: none
- Exit code: 0, command succeeded

## Concepts
- macOS code signing
- codesign
- Mach-O binary
- sshd-session

## Files
- `/usr/libexec/sshd-session`

_Importance: 3 · Confidence: 1_
