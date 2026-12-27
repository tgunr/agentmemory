---
type: CommandRun
title: Remote PHP file deployment via SSH with verification
description: SSH to root@10.1.2.1 replacing /alpha/sites/cc/designs/index.php
resource: agentmemory://observation/obs_mx9emz4j_c7c03c354bbf
tags: ["SSH deployment", "SHA256 verification", "atomic file replacement with backup", "PHP lint check", "commandrun"]
timestamp: 2026-12-04T19:56:49.363912+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 6
confidence: 1
---
# Summary

A remote deployment command replaced /alpha/sites/cc/designs/index.php on host 10.1.2.1 with a pre-verified candidate from /tmp. The script confirmed SHA256 hashes of both files, ran PHP syntax checks, created a timestamped backup, atomically installed the new file, and verified the resulting hash matched the expected target value.

## Facts
- Executed via SSH on root@10.1.2.1; command duration 47367ms, exit code 0, no error
- Live file: /alpha/sites/cc/designs/index.php; candidate: /tmp/hermes-verify-inlaystyles-index.php
- Verified SHA256 of live file equals ab9554f369c1f65aae1c48e35bf8ed9a270d9e9628ff8e5f3a0cd1fd2632a4e before replacement
- Verified SHA256 of candidate equals b774486c4028d71ee665ecc524787df2214bb53d907322179368296d1e09f039
- PHP syntax check (php -l) passed on both candidate and live file
- Created backup at /opt/panelrender/backups/designs-index-20261204T135649-before-multicolor-gold.php with umask 077 and mode 600
- Installed candidate over live file as root:root mode 644; final SHA256 matches target b774486c4028d71ee665ecc524787df2214bb53d907322179368296d1e09f039

## Concepts
- SSH deployment
- SHA256 verification
- atomic file replacement with backup
- PHP lint check

## Files
- `/alpha/sites/cc/designs/index.php`
- `/tmp/hermes-verify-inlaystyles-index.php`
- `/opt/panelrender/backups/designs-index-20261204T135649-before-multicolor-gold.php`

_Importance: 6 · Confidence: 1_
