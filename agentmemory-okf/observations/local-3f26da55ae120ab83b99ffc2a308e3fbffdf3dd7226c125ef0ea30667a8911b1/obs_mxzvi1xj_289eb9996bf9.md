---
type: CommandRun
title: Read security emails via himalaya CLI
description: Ran himalaya message read for default and gmail accounts
resource: agentmemory://observation/obs_mxzvi1xj_289eb9996bf9
tags: ["himalaya CLI email retrieval", "security advisory", "CVE-2026-123007 NGINX vulnerability", "CVE-2026-98432 Linux kernel vulnerability", "commandrun"]
timestamp: 2026-12-23T08:30:53.767383+00:00
source: agentmemory
session_id: local-3f26da55ae120ab83b99ffc2a308e3fbffdf3dd7226c125ef0ea30667a8911b1
importance: 5
confidence: 1
---
# Summary

A terminal command used himalaya to read two security notification emails. The Smithery notice disclosed unauthorized access to account details including API keys, while the TurnKey alert warned of actively exploited NGINX and Linux kernel vulnerabilities requiring urgent patching or rebooting.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default 370013 and --account gmail 114935
- Smithery email: unauthorized database access Dec 16, 12:30am-12:30pm Pacific; exposed emails, account names, API keys, connected service names
- TurnKey email: warns of CVE-2026-123007 (NGINX HTTP/2, exploited in wild) and CVE-2026-98432 (Linux kernel remote takeover)
- TurnKey advises checking kernel/NGINX patches; TurnKey 17 or earlier should upgrade to a supported release
- Tool call succeeded with status ok, duration 2338ms, no error

## Concepts
- himalaya CLI email retrieval
- security advisory
- CVE-2026-123007 NGINX vulnerability
- CVE-2026-98432 Linux kernel vulnerability

_Importance: 5 · Confidence: 1_
