---
type: CommandRun
title: Read email via himalaya CLI
description: Terminal command read message 370099 from default account
resource: agentmemory://observation/obs_my21q2tl_a1417d6c9c15
tags: ["himalaya email CLI", "terminal command", "email message read", "commandrun"]
timestamp: 2026-12-24T21:00:38.217131+00:00
source: agentmemory
session_id: local-faea4be38da0beedd795d7a61e278a510a7790a5061f1f6aca02aaef4cb53be7
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to read message 370099 from the default account. The email is a bill notification from samhouston@smarthub.coop to davec@mac.com, dated Dec 23, 2026, containing HTML content. The command completed successfully with exit code 0.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default 370099 2&gt;1 | head -40
- Email from: samhouston@smarthub.coop
- Email to: davec@mac.com
- Subject: Your Bills are Available
- Date: Wed, 23 Dec 2026 20:10:05 +0000
- Exit code: 0, duration: 1356 ms

## Concepts
- himalaya email CLI
- terminal command
- email message read

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
