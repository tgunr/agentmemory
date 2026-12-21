---
type: CommandRun
title: Inspected macOS mounts, /Volumes SMB shares, and SSH setup
description: Terminal command listing mounts, /Volumes contents, bashrc mappings, and SSH key/config
resource: agentmemory://observation/obs_mvaummmb_8d51a287bf1c
tags: ["smbfs mount", "/Volumes mapping", "macOS APFS", "Hermes SSH backend", "SSH key and config", "commandrun"]
timestamp: 2026-10-16T10:52:48.509719+00:00
source: agentmemory
session_id: 20261016_052544_912a20
importance: 5
confidence: 1
---
# Summary

The command enumerated mounts and /Volumes contents to understand the SMB share layout used by the Hermes SSH backend. It confirmed /Volumes/ai is an SMB mount and that ~/.startup/.bashrc maps each /Volumes name to a corresponding remote/Linux path. The SSH key was redacted and the SSH config output was not shown.

## Facts
- Host is macOS; mounts include APFS volumes /Volumes/4TB and /Volumes/Time Machine, plus CoreSimulator and Cryptex images.
- //davec@SAMBA/ai is mounted via smbfs at /Volumes/ai (mounted by davec).
- /Volumes contains: 3cl, 4TB, Macintosh HD, Time Machine, ai, alpha, beta, com.apple.TimeMachine.localsnapshots, davec, design, mcp, projects, www, zips.
- ~/.startup/.bashrc lines 679-694 map Mac /Volumes entries to Linux paths: /Volumes/davec→/home/davec, alpha→/alpha, beta→/beta, 3cl→/beta/3cl, design→/beta/design, zips→/beta/zips, www→/var/www, mcp→/home/mcp, projects→/home/projects.
- Comment in .bashrc states Mac /Volumes/<x> are SMB shares served by pve.local, used by the Hermes SSH backend.
- SSH public key content was redacted in the output; ~/.ssh/config contents were not displayed.

## Concepts
- smbfs mount
- /Volumes mapping
- macOS APFS
- Hermes SSH backend
- SSH key and config

## Files
- `/Users/davec/.startup/.bashrc`

_Importance: 5 · Confidence: 1_
