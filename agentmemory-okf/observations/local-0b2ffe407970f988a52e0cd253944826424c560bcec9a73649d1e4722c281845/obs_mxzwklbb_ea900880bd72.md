---
type: CommandRun
title: Read TurnKey security alert email via Himalaya
description: Terminal command read message 114935 from Gmail account
resource: agentmemory://observation/obs_mxzwklbb_ea900880bd72
tags: ["Himalaya email client", "security advisory", "CVE vulnerability", "commandrun"]
timestamp: 2026-12-23T09:00:51.815265+00:00
source: agentmemory
session_id: local-0b2ffe407970f988a52e0cd253944826424c560bcec9a73649d1e4722c281845
importance: 5
confidence: 1
---
# Summary

A terminal command used the Himalaya email client to read message 114935 from a Gmail account. The message was a TurnKey GNU/Linux security alert warning about two actively exploited vulnerabilities (NGINX CVE-2026-123007 and Linux kernel CVE-2026-98432) and advising users to apply security updates or upgrade unsupported releases. The command completed successfully with exit code 0 in 705ms.

## Facts
- Command: /opt/homebrew/bin/himalaya message read 114935 --account gmail
- Exit code: 0, duration: 705ms, no error
- Email from TurnKey GNU/Linux (security@turnkeylinux.org) to davec@polymicro.net
- Subject: TurnKey security alert - check NGINX and Linux kernel updates
- Alert covers CVE-2026-123007 (NGINX HTTP/2) and CVE-2026-98432 (Linux kernel)
- TurnKey 18/19 have fixes available; TurnKey 17 or earlier should upgrade to a supported release

## Concepts
- Himalaya email client
- security advisory
- CVE vulnerability

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
