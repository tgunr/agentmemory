---
type: CommandRun
title: Debug log and port check for Hermes remote display
description: Diagnosed Hermes runtime logs and checked ports 9333 and 9222
resource: agentmemory://observation/obs_mtd8ksqg_c3e564f31849
tags: ["Hermes remote display", "SSH session", "GPU hardware acceleration disabled", "TCP port listening check with lsof", "Chrome DevTools HTTP endpoint", "commandrun"]
timestamp: 2026-08-28T17:39:25.429212+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 3
confidence: 1
---
# Summary

A diagnostic command inspected the Hermes debug log and probed two ports. It found the session is detected as remote/SSH with GPU acceleration disabled, and no service responded on the checked ports.

## Facts
- tail -15 /tmp/hb-debug.log showed "[hermes] remote display detected (ssh-session); disabling GPU hardware acceleration to prevent flicker".
- Install stamp is 73bd9b74d517 (tg-main), marked [DIRTY] and built from local.
- lsof -iTCP:9333 -sTCP:LISTEN returned no output, indicating no listener on TCP port 9333.
- curl to http://127.0.0.1:9222/json/version produced no response output.
- The diagnostic command exited with code 0.

## Concepts
- Hermes remote display
- SSH session
- GPU hardware acceleration disabled
- TCP port listening check with lsof
- Chrome DevTools HTTP endpoint

## Files
- `/tmp/hb-debug.log`

_Importance: 3 · Confidence: 1_
