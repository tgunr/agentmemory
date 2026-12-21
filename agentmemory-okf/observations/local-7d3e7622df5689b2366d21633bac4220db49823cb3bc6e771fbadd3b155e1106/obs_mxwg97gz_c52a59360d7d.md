---
type: CommandRun
title: Read emails via himalaya CLI
description: terminal command read message IDs 369815, 369812 (default) and 114801 (gmail)
resource: agentmemory://observation/obs_mxwg97gz_c52a59360d7d
tags: ["himalaya email CLI", "message read", "email account switching", "commandrun"]
timestamp: 2026-12-20T23:00:48.275618+00:00
source: agentmemory
session_id: local-7d3e7622df5689b2366d21633bac4220db49823cb3bc6e771fbadd3b155e1106
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to read specific email messages from the default and gmail accounts. It retrieved a PwnCNC marketing email about brush material and a USAA insurance bill notification with zero-dollar automatic payment scheduled for January 1, 2027. The command succeeded with no errors, though output was truncated.

## Facts
- Command ran: himalaya message read --account default 369815 and 369812, plus himalaya message read --account gmail 114801
- Message 369815: From PwnCNC support@pwncnc.com, Subject about Brush Material (By the linear inch), dated 2026-12-20 20:44:09 +0000, text/html 16.56 KiB
- Message 369812: From USAA customer.service@mailcenter.usaa.com, Subject P&C Insurance Bill is Available, Bill ID 019753304-PC001, withdrawal $0.00 scheduled January 01, 2027
- Tool call completed successfully (status ok, duration 3967 ms, no error)
- Tool output truncated after showing USAA email HTML part

## Concepts
- himalaya email CLI
- message read
- email account switching

_Importance: 3 · Confidence: 1_
