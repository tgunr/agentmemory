---
type: CommandRun
title: SSH command inspects Music directory quarantine attributes on mini.local
description: Ran ls and xattr via SSH to check extended attributes on ~/Music/Music/Media.localized/Music
resource: agentmemory://observation/obs_my1h59dy_ced2b2734fe0
tags: ["macOS extended attributes", "com.apple.quarantine", "xattr", "SSH remote command execution", "commandrun"]
timestamp: 2026-12-24T11:24:34.630313+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 4
confidence: 1
---
# Summary

An SSH command was run on mini.local to list the Music directory and inspect its extended attributes. The directory has the com.apple.quarantine attribute set with origin com.apple.Music, indicating macOS quarantined it. This is diagnostic output with no changes made.

## Facts
- Command executed over SSH on host mini.local
- Target path: ~/Music/Music/Media.localized/Music
- Directory contains artist subfolders: "Amos, Tori" and "Everlast"
- Extended attribute com.apple.quarantine is set on the Music directory
- Quarantine attribute value: 0086;00000000;com.apple.Music;
- Command exit code was 0 with no error

## Concepts
- macOS extended attributes
- com.apple.quarantine
- xattr
- SSH remote command execution

## Files
- `~/Music/Music/Media.localized/Music`

_Importance: 4 · Confidence: 1_
