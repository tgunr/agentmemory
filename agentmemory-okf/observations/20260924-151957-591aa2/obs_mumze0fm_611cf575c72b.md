---
type: CommandRun
title: Checked /Applications/openwarp permissions and version
description: Symlink owned by root:admin (mode 700); version reports "Oz <unknown>"
resource: agentmemory://observation/obs_mumze0fm_611cf575c72b
tags: ["symlink", "file permissions", "macOS application", "version check", "commandrun"]
timestamp: 2026-09-29T17:59:36.367163+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 3
confidence: 1
---
# Summary

Attempted to take ownership and open permissions on /Applications/openwarp, but the symlink retained root:admin ownership and mode 700, causing ls to fail with Permission denied. Despite that, invoking the binary with --version worked and reported "Oz <unknown>".

## Facts
- /Applications/openwarp is a symlink with a 51-byte target, owned by root:admin with mode lrwx------ (700)
- sudo chown davec:admin and sudo chmod 777 did not change ownership or permissions (still root:admin, 700)
- ls -la /Applications/openwarp failed with "Permission denied"
- /Applications/openwarp --version succeeded and printed "Oz <unknown>" (exit code 0)
- Command required user approval due to world/other-writable permission request

## Concepts
- symlink
- file permissions
- macOS application
- version check

## Files
- `/Applications/openwarp`

_Importance: 3 · Confidence: 1_
