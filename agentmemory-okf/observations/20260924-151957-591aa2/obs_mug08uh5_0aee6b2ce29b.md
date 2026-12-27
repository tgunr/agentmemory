---
type: CommandRun
title: Attempted macOS codesign inspection failed with usage output
description: Ran codesign -d -i /usr/libexec/sshd-session and received usage instructions
resource: agentmemory://observation/obs_mug08uh5_0aee6b2ce29b
tags: ["macOS codesign", "code signing verification", "command usage error", "commandrun"]
timestamp: 2026-09-24T20:49:11.749007+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 3
confidence: 1
---
# Summary

The terminal command attempted to inspect code signing information for /usr/libexec/sshd-session, but codesign returned its usage message instead of certificate details. The exit code was 0, so the result may not indicate failure by itself.

## Facts
- The command exited with code 0 despite printing codesign usage text.
- Output showed codesign usage for sign, verify, display, hosting, and constraint validation.
- The invocation appears to place the target path /usr/libexec/sshd-session incorrectly for a display operation.

## Concepts
- macOS codesign
- code signing verification
- command usage error

## Files
- `/usr/libexec/sshd-session`

_Importance: 3 · Confidence: 1_
