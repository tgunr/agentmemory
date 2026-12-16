---
type: Error
title: Terminal command blocked by security policy
description: Attempted remote file deletion via SSH failed
resource: agentmemory://observation/obs_mxotgujw_4e35e5ecc538
tags: ["security policy enforcement", "remote command execution", "single-query mode", "SSH cleanup", "error"]
timestamp: 2026-12-15T14:48:30.380691+00:00
source: agentmemory
session_id: local-adb07e72de14bbbc9458907c42322e5d27f40336eedbe8512cdc8fec563b352f
importance: 5
confidence: 1
---
# Summary

The agent attempted to clean up temporary files on a remote host via SSH, but the command was blocked by the security engine because it involves deletions and is running in a non-interactive mode. An alternative approach that avoids direct deletions or a configuration change is required.

## Facts
- Command: ssh -o ConnectTimeout=8 root@10.1.2.1 'rm -f /tmp/newhash.txt /tmp/oldhash.txt /tmp/restored.txt /tmp/config.php.keep /tmp/config.php.keep2 /tmp/config.php.prev-reset'
- Error: Command flagged as dangerous (delete in root path) during single-query mode
- Policy requires user approval for dangerous commands unless approvals.single_query_mode is set to approve in config.yaml

## Concepts
- security policy enforcement
- remote command execution
- single-query mode
- SSH cleanup

_Importance: 5 · Confidence: 1_
