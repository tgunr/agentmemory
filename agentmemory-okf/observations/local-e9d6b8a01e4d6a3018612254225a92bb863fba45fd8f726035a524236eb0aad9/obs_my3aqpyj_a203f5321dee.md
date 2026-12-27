---
type: CommandRun
title: Read email message 370225 via himalaya CLI
description: Terminal command executed successfully, exit code 0
resource: agentmemory://observation/obs_my3aqpyj_a203f5321dee
tags: ["himalaya email CLI", "terminal command execution", "email message reading", "commandrun"]
timestamp: 2026-12-25T18:00:50.923314+00:00
source: agentmemory
session_id: local-e9d6b8a01e4d6a3018612254225a92bb863fba45fd8f726035a524236eb0aad9
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to read message 370225 from the default account. The email was an HTML message from Fidelity Investments about Vanguard Funds important information, sent to DAVEC@MAC.COM on December 25, 2026. The command completed successfully with exit code 0 and no errors.

## Facts
- Command: /opt/homebrew/bin/himalaya message read 370225 --account default 2>&1 | head -30
- Email from Fidelity Investments <Fidelity.Investments.email@shareholderdocs.fidelity.com>
- Subject: VANGUARD FUNDS Important Information
- Recipient: DAVEC@MAC.COM, Date: Fri, 25 Dec 2026 08:39:15 -0500
- Message body is text/html, 46.21 KiB, quoted-printable encoding
- Task ID: cron:4146a8cc1cca:a2e2bc3a22d341f997a4a0c232fc8184

## Concepts
- himalaya email CLI
- terminal command execution
- email message reading

_Importance: 3 · Confidence: 1_
