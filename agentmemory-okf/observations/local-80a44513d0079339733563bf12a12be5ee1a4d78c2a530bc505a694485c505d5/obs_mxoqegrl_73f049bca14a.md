---
type: CommandRun
title: Verify remote file integrity and permissions
description: SSH command to check sha256sum and ls -l for index.php
resource: agentmemory://observation/obs_mxoqegrl_73f049bca14a
tags: ["file integrity", "sha256sum", "remote file verification", "SSH", "commandrun"]
timestamp: 2026-12-15T13:22:40.353129+00:00
source: agentmemory
session_id: local-80a44513d0079339733563bf12a12be5ee1a4d78c2a530bc505a694485c505d5
importance: 3
confidence: 1
---
# Summary

The user executed a remote SSH command to verify the checksum and file metadata of index.php on a remote host. This was likely performed to ensure file integrity or to check recent modification timestamps during a deployment or investigation.

## Facts
- File path: /alpha/sites/cc/designs/index.php
- SHA256: bd5ae42ee0bda248d86b60f16706b803ccc73fd6d97e0cc7d803084da5b87de1
- Permissions: -rw-r--r--
- Owner/Group: davec:davec
- Size: 56274 bytes
- Last modified: Dec 15 07:14

## Concepts
- file integrity
- sha256sum
- remote file verification
- SSH

## Files
- `/alpha/sites/cc/designs/index.php`

_Importance: 3 · Confidence: 1_
