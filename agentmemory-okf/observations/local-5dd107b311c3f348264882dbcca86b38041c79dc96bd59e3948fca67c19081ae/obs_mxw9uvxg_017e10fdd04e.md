---
type: CommandRun
title: Read USAA insurance bill email via himalaya CLI
description: Terminal command read message 369812 from default account
resource: agentmemory://observation/obs_mxw9uvxg_017e10fdd04e
tags: ["himalaya CLI", "email client", "USAA insurance notification", "commandrun"]
timestamp: 2026-12-20T20:01:42.436430+00:00
source: agentmemory
session_id: local-5dd107b311c3f348264882dbcca86b38041c79dc96bd59e3948fca67c19081ae
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI email client to read message 369812 from the default account. The message was a USAA P&C insurance bill notification for Dave Carlton with Bill ID 019753304-PC001, scheduled for automatic payment on January 1, 2027 with a $0.00 withdrawal. The command completed successfully with exit code 0.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default 369812 2>&1
- Email from: USAA <USAA.customer.service@mailcenter.usaa.com>
- Email to: davec@mac.com
- Subject: Your USAA P&C Insurance Bill is Available
- Bill ID: 019753304-PC001
- Withdrawal Date: January 01, 2027
- Withdrawal Amount: $0.00
- Exit code: 0, status: ok, duration: 1083 ms

## Concepts
- himalaya CLI
- email client
- USAA insurance notification

_Importance: 3 · Confidence: 1_
