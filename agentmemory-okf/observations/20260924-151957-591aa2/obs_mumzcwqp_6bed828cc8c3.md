---
type: CommandRun
title: Replaced /Applications/openwarp with symlink to debug build
description: post_tool_call terminal command
resource: agentmemory://observation/obs_mumzcwqp_6bed828cc8c3
tags: ["symbolic link", "debug build", "macOS Applications folder", "sudo file replacement", "commandrun"]
timestamp: 2026-09-29T17:58:44.926120+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 5
confidence: 1
---
# Summary

The user replaced /Applications/openwarp with a symlink to a locally built debug binary using sudo. The symlink was created but listing it directly returned permission denied, and executing it printed "Oz <unknown>" as its version output. The command was flagged for deleting in a root path and auto-approved.

## Facts
- Removed /Applications/openwarp with sudo rm -f
- Created symlink /Applications/openwarp -> /Users/davec/Desktop/openwarp/target/debug/warp-oss
- Symlink owned by root:admin; ls -la returned Permission denied
- Running /Applications/openwarp --version outputs "Oz <unknown>"
- Exit code 0; command flagged for delete in root path and auto-approved by smart approval

## Concepts
- symbolic link
- debug build
- macOS Applications folder
- sudo file replacement

## Files
- `/Applications/openwarp`
- `/Users/davec/Desktop/openwarp/target/debug/warp-oss`

_Importance: 5 · Confidence: 1_
