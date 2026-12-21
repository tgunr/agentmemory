---
type: CommandRun
title: Create temp dir for carlton verification
description: mktemp -d with TMPDIR=/tmp override succeeded
resource: agentmemory://observation/obs_mx988ahk_c3b1feb802cb
tags: ["mktemp temp directory", "TMPDIR environment variable override", "shell command execution", "verification workspace setup", "commandrun"]
timestamp: 2026-12-04T16:57:26.552337+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 2
confidence: 1
---
# Summary

A temporary working directory was created for the "carlton" verification flow using mktemp with an inline TMPDIR=/tmp override. The command succeeded, but the resulting path was still under macOS's per-user /var/folders temp root, indicating the TMPDIR override did not redirect mktemp's output as intended. Any later steps relying on the directory being in /tmp should use the returned path instead.

## Facts
- Command: TMPDIR=/tmp mktemp -d -t hermes-verify-carlton
- Exit code 0, no error
- Returned path: /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/hermes-verify-carlton.0hI0sX8B0k
- Despite TMPDIR=/tmp being set, the created directory landed under /var/folders/.../T (macOS per-user temp location), not /tmp
- Duration 84ms

## Concepts
- mktemp temp directory
- TMPDIR environment variable override
- shell command execution
- verification workspace setup

## Files
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/hermes-verify-carlton.0hI0sX8B0k`

_Importance: 2 · Confidence: 1_
