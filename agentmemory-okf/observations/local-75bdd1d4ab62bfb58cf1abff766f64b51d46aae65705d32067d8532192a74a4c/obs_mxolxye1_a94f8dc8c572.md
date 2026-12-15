---
type: CommandRun
title: Investigate Git and Git-LFS environments
description: Checking system paths and versions for Git and Git-LFS
resource: agentmemory://observation/obs_mxolxye1_a94f8dc8c572
tags: ["git-lfs", "environment discovery", "darwin arm64", "binary path resolution", "commandrun"]
timestamp: 2026-12-15T11:17:51.577996+00:00
source: agentmemory
session_id: local-75bdd1d4ab62bfb58cf1abff766f64b51d46aae65705d32067d8532192a74a4c
importance: 3
confidence: 1
---
# Summary

The user executed a compound command to locate all available git and git-lfs binaries and verify their versions. This was done to identify which version is active in the current environment and to check for conflicts between Homebrew and GitKraken installations.

## Facts
- Git-LFS version: 3.8.0 (GitHub; darwin arm64; go 1.27.1)
- System Git version: 2.56.0 (from /opt/homebrew/bin/git)
- Git-LFS path locations: /opt/homebrew/bin/git-lfs and inside GitKraken.app
- Detected GitKraken's internal git version as 2.56.1

## Concepts
- git-lfs
- environment discovery
- darwin arm64
- binary path resolution

## Files
- `/opt/homebrew/bin/git`
- `/opt/homebrew/bin/git-lfs`
- `/usr/bin/git`
- `/Applications/GitKraken.app/Contents/Resources/app.asar.unpacked/git/bin/git`

_Importance: 3 · Confidence: 1_
