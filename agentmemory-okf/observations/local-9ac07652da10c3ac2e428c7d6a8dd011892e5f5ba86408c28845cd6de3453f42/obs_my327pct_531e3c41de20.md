---
type: CommandRun
title: Read email message 370225 via himalaya
description: Terminal command to read Fidelity Investments email about Vanguard Funds
resource: agentmemory://observation/obs_my327pct_531e3c41de20
tags: ["himalaya email client", "terminal command execution", "MIME email parsing", "commandrun"]
timestamp: 2026-12-25T14:02:06.749551+00:00
source: agentmemory
session_id: local-9ac07652da10c3ac2e428c7d6a8dd011892e5f5ba86408c28845cd6de3453f42
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya email client to read message 370225 from the default account, retrieving a Fidelity Investments email about Vanguard Funds. The command completed successfully with exit code 0 in 1317ms, outputting email headers and the beginning of the HTML body.

## Facts
- Executed: /opt/homebrew/bin/himalaya message read --account default 370225 2&>1 | head -25
- Email from Fidelity Investments <Fidelity.Investments.email@shareholderdocs.fidelity.com> to DAVEC@MAC.COM
- Subject: VANGUARD FUNDS Important Information
- Date: Fri, 25 Dec 2026 08:39:15 -0500
- Status: ok, exit_code 0, duration 1317ms, no error

## Concepts
- himalaya email client
- terminal command execution
- MIME email parsing

_Importance: 3 · Confidence: 1_
