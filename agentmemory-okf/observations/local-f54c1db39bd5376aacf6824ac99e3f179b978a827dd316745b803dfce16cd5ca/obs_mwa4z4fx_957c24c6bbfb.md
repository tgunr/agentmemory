---
type: CommandRun
title: Force-remount SMB share /Volumes/ai and verify Ollama models
description: Killed stale probe, force-unmounted and remounted SAMBA share via keychain
resource: agentmemory://observation/obs_mwa4z4fx_957c24c6bbfb
tags: ["SMB remount macOS", "diskutil unmount force", "mount_smbfs keychain auth", "macOS volume mounts", "Ollama model directory", "NAS storage troubleshooting", "ollama 模型目录", "commandrun"]
timestamp: 2026-11-10T03:34:23.802811+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 5
confidence: 1
---
# Summary

A stuck probe was killed and the SMB volume /Volumes/ai was force-unmounted with diskutil and remounted via keychain-authenticated mount_smbfs. The subsequent listing of /Volumes/ai/ollama/.ollama/models confirms the share is healthy again and the Ollama model store (blobs, manifests, manifests-v2, metadata) is accessible. This restores access to the NAS-backed model directory after what appears to have been a hung mount/IO state.

## Facts
- Killed probe process PID 99518 (stderr suppressed); output "probe killed"
- "sudo diskutil unmount force /Volumes/ai" succeeded: "Unmount successful for /Volumes/ai"; mount count on /Volumes/ai dropped to 0
- Fallback path designed: if diskutil fails, try "sudo umount -f /Volumes/ai"
- Remounted with "mount_smbfs //davec@SAMBA/ai /Volumes/ai", credentials from keychain; password pattern scrubbed from output via sed
- mount confirms: "//davec@SAMBA/ai on /Volumes/ai (smbfs, nodev, nosuid, mounted by davec)"
- Stat test "ls /Volumes/ai/ollama/.ollama/models" succeeded, listing: blobs, manifests, manifests-v2, metadata
- Exit code 0, no errors; timeout 180 on the terminal call

## Concepts
- SMB remount macOS
- diskutil unmount force
- mount_smbfs keychain auth
- macOS volume mounts
- Ollama model directory
- NAS storage troubleshooting
- ollama 模型目录

## Files
- `/Volumes/ai`
- `/Volumes/ai/ollama/.ollama/models`
- `/Volumes/ai/ollama/.ollama/models/blobs`
- `/Volumes/ai/ollama/.ollama/models/manifests`
- `/Volumes/ai/ollama/.ollama/models/manifests-v2`
- `/Volumes/ai/ollama/.ollama/models/metadata`

_Importance: 5 · Confidence: 1_
