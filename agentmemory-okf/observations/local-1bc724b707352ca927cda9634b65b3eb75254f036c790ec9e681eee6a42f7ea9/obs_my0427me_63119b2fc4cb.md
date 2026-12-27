---
type: CommandRun
title: Read two Gmail emails via himalaya CLI about TurnKey security alerts
description: Terminal command read messages 114935 and 114947 from gmail account
resource: agentmemory://observation/obs_my0427me_63119b2fc4cb
tags: ["email security monitoring", "CVE-2026-123007 NGINX HTTP/2 vulnerability", "CVE-2026-98432 Linux kernel remote takeover", "TurnKey Linux security updates", "himalaya CLI email client", "inbox triage", "commandrun"]
timestamp: 2026-12-23T12:30:31.190992+00:00
source: agentmemory
session_id: local-1bc724b707352ca927cda9634b65b3eb75254f036c790ec9e681eee6a42f7ea9
importance: 6
confidence: 1
---
# Summary

A terminal command read two Gmail messages using the himalaya CLI. The first is a TurnKey security alert about actively exploited NGINX and Linux kernel CVEs requiring patching and rebooting. The second is an inbox triage summary confirming that same TurnKey alert needs attention. No errors occurred.

## Facts
- Command used /opt/homebrew/bin/himalaya message read --account gmail for IDs 114935 and 114947 with head -35
- Email 114935 from TurnKey GNU/Linux warns of NGINX CVE-2026-123007 (HTTP/2 remote code execution in the wild) and Linux kernel CVE-2026-98432 (remote takeover)
- TurnKey 18/19 have security fixes available; may need reboot to activate patched kernel
- Email 114947 is an inbox triage summary for Wed 2026-12-23 covering both himalaya accounts
- Triage flags TurnKey security alert (NGINX CVE-2026-123007, kernel CVE-2026-98432) as action without reply: patch and reboot TurnKey hosts
- Task ID: cron:4146a8cc1cca:dc23611463de4183b22ea62ca79c3949; status ok, no error

## Concepts
- email security monitoring
- CVE-2026-123007 NGINX HTTP/2 vulnerability
- CVE-2026-98432 Linux kernel remote takeover
- TurnKey Linux security updates
- himalaya CLI email client
- inbox triage

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 6 · Confidence: 1_
