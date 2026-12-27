---
type: CommandRun
title: Verified index.php integrity via SSH checksum comparison
description: Compared local and remote SHA256 hashes of /alpha/sites/cc/designs/index.php
resource: agentmemory://observation/obs_mx9gijuy_2c193acd3bbd
tags: ["SHA256 checksum verification", "SSH remote file comparison", "ファイル整合性検証", "commandrun"]
timestamp: 2026-12-04T20:49:22.186454+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

A terminal command copied a local index.php to a temporary directory, computed its SHA256 hash, and compared it against the remote file's hash via SSH on 10.1.2.1. Both checksums matched exactly, confirming the remote file is identical to the local copy. This matters as an integrity verification step before further operations on the remote design file.

## Facts
- Command created temp dir /tmp/hermes-verify-real-pockets.iRFg1XEt and copied /Volumes/alpha/sites/cc/designs/index.php into it
- Local SHA256: 4d55185bf44cc04dba6921b682632c1cf03feb436c714c05920993b3e28baac5
- Remote SHA256 (root@10.1.2.1:/alpha/sites/cc/designs/index.php): 4d55185bf44cc04dba6921b682632c1cf03feb436c714c05920993b3e28baac5
- Checksums matched; exit code 0; status ok; no errors
- Command duration: 56398 ms; tool_call_id: call_h4WfHOlZEZcbWIs47H3cP0lY

## Concepts
- SHA256 checksum verification
- SSH remote file comparison
- ファイル整合性検証

## Files
- `/Volumes/alpha/sites/cc/designs/index.php`
- `/alpha/sites/cc/designs/index.php`
- `/tmp/hermes-verify-real-pockets.iRFg1XEt/index.php`

_Importance: 5 · Confidence: 1_
