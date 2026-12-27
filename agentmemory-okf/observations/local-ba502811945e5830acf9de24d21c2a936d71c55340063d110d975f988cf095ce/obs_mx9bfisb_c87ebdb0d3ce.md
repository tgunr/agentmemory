---
type: CommandRun
title: Verify deployed Carlton designs index.php matches local copy
description: SHA256 comparison across local, verify temp, and live server files
resource: agentmemory://observation/obs_mx9bfisb_c87ebdb0d3ce
tags: ["deployment verification", "SHA256 hash comparison", "remote file sync check", "commandrun"]
timestamp: 2026-12-04T18:27:02.747020+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 4
confidence: 1
---
# Summary

Verified that the Carlton designs index.php deployed on the live server matches the local copy and the verify temp copy byte-for-byte via SHA256. The gallery-black-inlay.php variant differs as expected. Deployment sync confirmed with no drift.

## Facts
- Local /Volumes/alpha/sites/cc/designs/index.php hash: f28031516123476e52d94001dbf2456bcb3279af6cc65542e37388c556ef4ec2
- Verify temp /tmp/hermes-verify-carlton.1vZckvzA/gallery.php hash: f28031516123476e52d94001dbf2456bcb3279af6cc65542e37388c556ef4ec2 (identical to local)
- Verify temp /tmp/hermes-verify-carlton.1vZckvzA/gallery-black-inlay.php hash: a2a5eb1473172f2a8bf663cc37ce58cf5919714170225235fcfa9bc8e06d358b (different)
- Live server /alpha/sites/cc/designs/index.php hash: f28031516123476e52d94001dbf2456bcb3279af6cc65542e37388c556ef4ec2 (identical to local and verify copy)
- Live file metadata: owner root:root, mode 644, size 24728 bytes, mtime 2026-12-04 11:25:47 -0600
- Local, verify gallery.php, and live server index.php are all byte-identical

## Concepts
- deployment verification
- SHA256 hash comparison
- remote file sync check

## Files
- `/Volumes/alpha/sites/cc/designs/index.php`
- `/tmp/hermes-verify-carlton.1vZckvzA/gallery.php`
- `/tmp/hermes-verify-carlton.1vZckvzA/gallery-black-inlay.php`
- `/alpha/sites/cc/designs/index.php`

_Importance: 4 · Confidence: 1_
