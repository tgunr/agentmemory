---
type: CommandRun
title: Read TurnKey security alert email about NGINX and Linux kernel CVEs
description: himalaya message read on the gmail account, message id 114935, returned a TurnKey GNU/Linux security advisory.
resource: agentmemory://observation/obs_mxzxmtg6_7cfbf3f063d4
tags: ["TurnKey GNU/Linux security alerts", "CVE-2026-123007", "CVE-2026-98432", "NGINX HTTP/2 vulnerability", "Linux kernel remote code execution", "himalaya mail client CLI", "Debian security tracker", "commandrun"]
timestamp: 2026-12-23T09:30:35.286159+00:00
source: agentmemory
session_id: local-2210934a8cd1dfa88628362acd5a31317ba52844e0aab50c2003c3234c95c77d
importance: 3
confidence: 1
---
# Summary

A scheduled mailbox check surfaced a TurnKey GNU/Linux security advisory concerning two remotely exploitable vulnerabilities: an HTTP/2 NGINX flaw and a Linux kernel flaw. The recipient is on TurnKey Linux, so the actionable details are the patched package availability and the need to reboot for a patched kernel, or upgrade if running TurnKey 17 or older.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account gmail 114935, exit code 0, 874ms duration, no error.
- Email from TurnKey GNU/Linux security@turnkeylinux.org to davec@polymicro.net, dated Wed, 23 Dec 2026 03:45:02 +0000, subject "TurnKey security alert - check NGINX and Linux kernel updates".
- CVE-2026-123007 affects NGINX servers using HTTP/2 and exploitation has been reported in the wild.
- CVE-2026-98432 affects the Linux kernel even on servers not running NGINX; researchers demonstrated remote takeover.
- TurnKey 18 and 19 have security fixes available; automatic updates may already have applied them but a reboot may be needed to activate the patched kernel.
- TurnKey 17 and earlier are out of standard Debian security support and should be upgraded to a supported release as soon as possible.
- Advisory links: turnkeylinux.org blog post for CVE-2026-98432, debian security tracker page for CVE-2026-123007, forum.turnkeylinux.org for help, plus a TurnKey security-alert unsubscribe URL.

## Concepts
- TurnKey GNU/Linux security alerts
- CVE-2026-123007
- CVE-2026-98432
- NGINX HTTP/2 vulnerability
- Linux kernel remote code execution
- himalaya mail client CLI
- Debian security tracker

_Importance: 3 · Confidence: 1_
