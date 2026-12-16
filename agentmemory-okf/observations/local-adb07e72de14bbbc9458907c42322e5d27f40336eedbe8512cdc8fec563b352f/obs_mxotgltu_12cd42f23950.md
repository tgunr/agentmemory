---
type: Error
title: Command Blocked by Security Policy
description: Terminal execution failed due to dangerous command restrictions
resource: agentmemory://observation/obs_mxotgltu_12cd42f23950
tags: ["security policy enforcement", "command sandboxing", "SSH remote execution", "single-query mode", "error"]
timestamp: 2026-12-15T14:48:19.074174+00:00
source: agentmemory
session_id: local-adb07e72de14bbbc9458907c42322e5d27f40336eedbe8512cdc8fec563b352f
importance: 7
confidence: 1
---
# Summary

An attempt to execute a complex SSH command involving file deletion in a root-adjacent path was blocked by the security engine. The agent needs to find a non-destructive or alternative approach that avoids the prohibited 'rm' operations or requires explicit user approval configuration.

## Facts
- Command attempted to perform 'rm -f' on multiple files in /tmp/ via SSH.
- The system blocked the execution because it was a single-query run (-q) triggered by an AI agent without manual user approval.
- The command intended to restore a PHP config file, adjust permissions, and verify bcrypt hashes.

## Concepts
- security policy enforcement
- command sandboxing
- SSH remote execution
- single-query mode

## Files
- `/alpha/sites/cc-admin/config.php`
- `/tmp/config.php.prev-reset`

_Importance: 7 · Confidence: 1_
