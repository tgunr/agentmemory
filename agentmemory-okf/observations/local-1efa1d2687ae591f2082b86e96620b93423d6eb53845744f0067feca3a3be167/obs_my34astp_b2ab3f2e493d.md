---
type: CommandRun
title: Read Fidelity email message 370225 via himalaya
description: Terminal command retrieved email about Vanguard Funds from iCloud account
resource: agentmemory://observation/obs_my34astp_b2ab3f2e493d
tags: ["himalaya CLI email client", "email retrieval via terminal", "HTML email parsing", "commandrun"]
timestamp: 2026-12-25T15:00:30.445033+00:00
source: agentmemory
session_id: local-1efa1d2687ae591f2082b86e96620b93423d6eb53845744f0067feca3a3be167
importance: 3
confidence: 1
---
# Summary

A terminal command ran himalaya to read email message 370225, retrieving a Fidelity Investments notification about Vanguard Funds. The email was an HTML message delivered to DAVEC@MAC.COM on December 25, 2026, and the command completed successfully with the raw HTML headers and beginning of the body captured in output.

## Facts
- Command used himalaya CLI at /opt/homebrew/bin/himalaya to read message 370225 from account default
- Email from Fidelity Investments <Fidelity.Investments.email@shareholderdocs.fidelity.com> to DAVEC@MAC.COM
- Subject: VANGUARD FUNDS Important Information; Date: Fri, 25 Dec 2026 08:39:15 -0500
- Email body is text/html (46.21 KiB), charset=UTF-8, Content-Transfer-Encoding: quoted-printable
- Command succeeded with exit_code 0, duration 892ms, no errors

## Concepts
- himalaya CLI email client
- email retrieval via terminal
- HTML email parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
