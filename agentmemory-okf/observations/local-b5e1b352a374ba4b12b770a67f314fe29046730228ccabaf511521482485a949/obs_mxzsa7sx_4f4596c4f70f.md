---
type: CommandRun
title: himalaya email check: TurnKey security alert and junk folders
description: Terminal command read Gmail message 114935 and listed iCloud/Gmail junk mail
resource: agentmemory://observation/obs_mxzsa7sx_4f4596c4f70f
tags: ["himalaya email client", "security alert", "CVE-2026-123007", "CVE-2026-98432", "junk mail / spam folder", "commandrun"]
timestamp: 2026-12-23T07:00:49.281690+00:00
source: agentmemory
session_id: local-b5e1b352a374ba4b12b770a67f314fe29046730228ccabaf511521482485a949
importance: 5
confidence: 1
---
# Summary

A terminal command ran himalaya to read a TurnKey security alert email about critical NGINX and Linux kernel vulnerabilities, then listed junk mail from iCloud and Gmail accounts. The alert warns of actively exploited vulnerabilities and provides patch/reboot guidance for TurnKey servers.

## Facts
- Command used himalaya message read --account gmail 114935 to read a TurnKey GNU/Linux security alert email
- Alert covers NGINX CVE-2026-123007 (HTTP/2, exploitation in the wild) and Linux kernel CVE-2026-98432 (remote takeover)
- TurnKey 18/19 have security fixes available; may require reboot to activate patched kernel
- TurnKey 17 or earlier should upgrade to a supported release
- Command also listed iCloud default Junk and Gmail [Gmail]/Spam envelopes via himalaya envelope list
- Task completed successfully with status ok, duration 2580ms, no error

## Concepts
- himalaya email client
- security alert
- CVE-2026-123007
- CVE-2026-98432
- junk mail / spam folder

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
