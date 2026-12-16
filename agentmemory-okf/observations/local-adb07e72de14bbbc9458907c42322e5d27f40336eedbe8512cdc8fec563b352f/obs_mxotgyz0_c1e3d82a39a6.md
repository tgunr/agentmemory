---
type: Error
title: Command Blocked: Dangerous find -delete usage
description: Terminal command execution failed due to security policy
resource: agentmemory://observation/obs_mxotgyz0_c1e3d82a39a6
tags: ["security policy", "dangerous commands", "find -delete", "remote command execution", "SSH", "error"]
timestamp: 2026-12-15T14:48:36.108990+00:00
source: agentmemory
session_id: local-adb07e72de14bbbc9458907c42322e5d27f40336eedbe8512cdc8fec563b352f
importance: 5
confidence: 1
---
# Summary

An attempt to clean up temporary configuration and hash files via a remote SSH command was blocked by the security engine. The 'find -delete' pattern is flagged as dangerous in automated modes to prevent accidental data loss.

## Facts
- The command attempted to use 'find -delete' over SSH on remote host 10.1.2.1
- Target files included: newhash.txt, oldhash.txt, restored.txt, config.php.keep*, and config.php.prev-reset
- The execution was blocked because it was run in single-query mode (-q) without user approval for dangerous commands

## Concepts
- security policy
- dangerous commands
- find -delete
- remote command execution
- SSH

## Files
- `/tmp/newhash.txt`
- `/tmp/oldhash.txt`
- `/tmp/restored.txt`
- `/tmp/config.php.keep*`
- `/tmp/config.php.prev-reset`

_Importance: 5 · Confidence: 1_
