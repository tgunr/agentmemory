---
type: CommandRun
title: Read TurnKey security alert email via himalaya CLI
description: Terminal command read Gmail message 114935 about NGINX and kernel CVEs
resource: agentmemory://observation/obs_my02zgbr_d0f9a63855f0
tags: ["himalaya CLI email client", "security advisory", "CVE-2026-123007", "CVE-2026-98432", "TurnKey Linux security update", "NGINX HTTP/2 vulnerability", "Linux kernel remote takeover", "commandrun"]
timestamp: 2026-12-23T12:00:22.887485+00:00
source: agentmemory
session_id: local-65308a3f59e2713b85dff8ada54a5da5f4dd9eb51df5c999ef45786cdd6107f6
importance: 5
confidence: 1
---
# Summary

A terminal command used the himalaya CLI email client to read message 114935 from a Gmail account. The message was a TurnKey GNU/Linux security alert warning about two actively exploited vulnerabilities: NGINX CVE-2026-123007 (HTTP/2 remote code execution) and Linux kernel CVE-2026-98432 (remote takeover). The alert advises TurnKey 18/19 users to apply security updates and reboot, while urging TurnKey 17 or earlier users to upgrade to a supported release.

## Facts
- Command: /opt/homebrew/bin/himalaya message read 114935 --account gmail 2>&1 | head -60
- Exit code 0, output retrieved successfully in 800ms
- Email from TurnKey GNU/Linux <security@turnkeylinux.org> to davec@polymicro.net
- Subject: TurnKey security alert - check NGINX and Linux kernel updates
- NGINX CVE-2026-123007 affects HTTP/2 servers, exploitation reported in the wild
- Linux kernel CVE-2026-98432 allows remote takeover, affects servers without NGINX
- TurnKey 18/19 have fixes available; TurnKey 17 or earlier should upgrade to a supported release

## Concepts
- himalaya CLI email client
- security advisory
- CVE-2026-123007
- CVE-2026-98432
- TurnKey Linux security update
- NGINX HTTP/2 vulnerability
- Linux kernel remote takeover

## Files
- `none`

_Importance: 5 · Confidence: 1_
