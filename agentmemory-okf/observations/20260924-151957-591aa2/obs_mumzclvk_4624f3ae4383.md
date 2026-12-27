---
type: CommandRun
title: Created symlink to warp-oss debug binary and checked version
description: Terminal command executed with sudo approval
resource: agentmemory://observation/obs_mumzclvk_4624f3ae4383
tags: ["symbolic link", "sudo privilege escalation", "debug build", "version command", "commandrun"]
timestamp: 2026-09-29T17:58:30.846304+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 5
confidence: 1
---
# Summary

The user linked the debug build of warp-oss into /Applications via sudo and attempted to verify the installation. The symlink was created successfully, but the version string returned "Oz <unknown>" instead of a proper semver, suggesting the debug binary may not report version information correctly. The command was explicitly approved due to privilege escalation.

## Facts
- Created symbolic link /Applications/openwarp → /Users/davec/Desktop/openwarp/target/debug/warp-oss using sudo ln -sf
- ls -la /Applications/openwarp shows root:admin owned symlink dated Sep 29 12:58, with "Permission denied" message in output
- Running /Applications/openwarp --version outputs "Oz <unknown>"
- Command exit code was 0 with no error
- Operation required user approval due to sudo with combined-flag privilege escalation

## Concepts
- symbolic link
- sudo privilege escalation
- debug build
- version command

## Files
- `/Applications/openwarp`
- `/Users/davec/Desktop/openwarp/target/debug/warp-oss`

_Importance: 5 · Confidence: 1_
