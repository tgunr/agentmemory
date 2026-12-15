---
type: discovery
title: Samba Mount Access & TCC Constraints
description: Documentation of macOS Samba mount behaviors and permission limitations
resource: agentmemory://observation/obs_mxohn4wq_9cc4ed9b8881
tags: ["macOS TCC sandbox", "Samba mount latency", "SMB write failures", "SSH backend limitations", "Filesystem permissions (EACCES vs EPERM)", "discovery"]
timestamp: 2026-12-15T09:17:28.346182+00:00
source: agentmemory
session_id: local-53ba8f631e7993a6608042dbaaf54b81784c0ef897ae9637ba3f66aabf20116f
importance: 8
confidence: 1
---
# Summary

The agent retrieved documentation detailing how to handle file mutations on Samba mounts. It identifies a critical TCC sandbox limitation where the SSH backend is denied write access to /Volumes/, necessitating either GUI-based workarounds or direct SSH access to the underlying server filesystem.

## Facts
- SSH terminal backend cannot write to Samba mounts or even local APFS volumes due to macOS TCC sandbox (Error: Operation not permitted).
- Backend reads of /Volumes/* work, but writes are blocked by TCC.
- /Volumes/work is a local 4TB SSD.
- /Volumes/davec is a separate Samba mount (user home share).
- /Volumes/projects is a separate Samba mount where projects live.
- /Volumes/AI is a separate Samba share (//davec@SAMBA/ai).
- Direct SSH to the Samba server (e.g., pve.local) to operate on the native filesystem is the preferred fix for write failures.

## Concepts
- macOS TCC sandbox
- Samba mount latency
- SMB write failures
- SSH backend limitations
- Filesystem permissions (EACCES vs EPERM)

## Files
- `/Volumes/work`
- `/Volumes/davec`
- `/Volumes/projects`
- `/Volumes/AI`

_Importance: 8 · Confidence: 1_
