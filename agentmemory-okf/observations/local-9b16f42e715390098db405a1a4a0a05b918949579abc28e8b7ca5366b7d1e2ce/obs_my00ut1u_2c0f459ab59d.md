---
type: CommandRun
title: TurnKey security alert email read via himalaya
description: Terminal command read Gmail message 114935 about NGINX and kernel CVEs
resource: agentmemory://observation/obs_my00ut1u_2c0f459ab59d
tags: ["himalaya CLI", "email retrieval", "TurnKey Linux", "CVE-2026-123007", "CVE-2026-98432", "security advisory", "commandrun"]
timestamp: 2026-12-23T11:00:46.866479+00:00
source: agentmemory
session_id: local-9b16f42e715390098db405a1a4a0a05b918949579abc28e8b7ca5366b7d1e2ce
importance: 5
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to read email message 114935 from a Gmail account. The message was a TurnKey GNU/Linux security alert warning about actively exploited NGINX and Linux kernel vulnerabilities, with guidance to update affected servers and reboot to activate patched kernels.

## Facts
- Command: /opt/homebrew/bin/himalaya --account gmail message read 114935 2>&1 | head -60
- Tool: terminal, exit_code: 0, duration_ms: 965, status: ok
- Email from TurnKey GNU/Linux <security@turnkeylinux.org> with subject "TurnKey security alert - check NGINX and Linux kernel updates"
- Alert covers CVE-2026-123007 (NGINX HTTP/2, exploited in wild) and CVE-2026-98432 (Linux kernel, remote takeover demonstrated)
- Recommendations include applying TurnKey 18/19 security fixes, rebooting for patched kernel, and upgrading TurnKey 17 or earlier

## Concepts
- himalaya CLI
- email retrieval
- TurnKey Linux
- CVE-2026-123007
- CVE-2026-98432
- security advisory

_Importance: 5 · Confidence: 1_
