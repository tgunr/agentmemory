---
type: discovery
title: Skill Discovery: samba-mount-access
description: Retrieving technical documentation for Samba mount operations
resource: agentmemory://observation/obs_muyg7ov5_ed9cd32e1021
tags: ["macOS TCC sandbox", "Samba mount latency", "SMB protocol quirks", "SSH backend write restrictions", "Filesystem mutation", "discovery"]
timestamp: 2026-10-07T18:36:02.843406+00:00
source: agentmemory
session_id: 0f34d0593386
importance: 7
confidence: 1
---
# Summary

The agent retrieved the 'samba-mount-access' skill documentation to understand how to handle file mutations on networked volumes. The documentation outlines critical TCC sandbox limitations for the SSH backend and provides a high-performance strategy of using native SSH access to the server host to bypass Samba protocol quirks and TCC write blocks.

## Facts
- The agent's SSH terminal backend is subject to macOS TCC (Transparency, Consent, and Control) sandbox restrictions, preventing writes to Samba mounts and even local APFS volumes.
- Write failure via SSH manifests as "Operation not permitted" (EPERM), whereas share permission issues manifest as "Permission denied" (EACCES).
- The recommended workaround for writes is to SSH directly into the Samba server (e.g., pve.local) and operate on the native filesystem rather than via the Samba protocol.
- Identified distinct volumes: /Volumes/work (Local SSD), /Volumes/davec (Samba), /Volumes/projects (Samba), and /Volumes/AI (Samba).
- SwiftPM builds on /Volumes/davec require --build-path /tmp to avoid a specific Samba "rename-File-exists" bug.

## Concepts
- macOS TCC sandbox
- Samba mount latency
- SMB protocol quirks
- SSH backend write restrictions
- Filesystem mutation

## Files
- `skills/samba-mount-access`

_Importance: 7 · Confidence: 1_
