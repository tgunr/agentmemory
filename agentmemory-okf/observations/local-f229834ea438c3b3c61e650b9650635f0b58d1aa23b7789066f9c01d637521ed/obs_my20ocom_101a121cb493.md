---
type: CommandRun
title: Read security alert email via himalaya CLI
description: Terminal command read Gmail message 114935 about TurnKey Linux security updates
resource: agentmemory://observation/obs_my20ocom_101a121cb493
tags: ["email CLI client", "security vulnerability advisory", "CVE-2026-123007", "CVE-2026-98432", "TurnKey Linux", "remote code execution", "commandrun"]
timestamp: 2026-12-24T20:31:18.070210+00:00
source: agentmemory
session_id: local-f229834ea438c3b3c61e650b9650635f0b58d1aa23b7789066f9c01d637521ed
importance: 4
confidence: 1
---
# Summary

A terminal command used the himalaya email client to read Gmail message 114935, retrieving a TurnKey GNU/Linux security alert. The email warns of two actively exploitable vulnerabilities affecting NGINX and the Linux kernel, and advises checking patches or upgrading unsupported releases. This surfaces actionable security remediation information for the recipient's server infrastructure.

## Facts
- Command executed: /opt/homebrew/bin/himalaya message read --account gmail 114935 2&>1 | head -35
- Exit code: 0, duration: 698ms, status: ok, no error
- Email from TurnKey GNU/Linux security@turnkeylinux.org to davec@polymicro.net
- Subject: TurnKey security alert - check NGINX and Linux kernel updates
- Advisory covers NGINX CVE-2026-123007 (HTTP/2, exploited in the wild) and Linux kernel CVE-2026-98432 (remote takeover)
- TurnKey 18/19 may need reboot after automatic updates; TurnKey 17 or earlier should upgrade to supported release

## Concepts
- email CLI client
- security vulnerability advisory
- CVE-2026-123007
- CVE-2026-98432
- TurnKey Linux
- remote code execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
