---
type: CommandRun
title: Read email message 370225 via himalaya CLI
description: Terminal command to read Fidelity Investments email about Vanguard funds
resource: agentmemory://observation/obs_my3g3u37_b7a6d5e7978e
tags: ["himalaya email client", "terminal command execution", "HTML email parsing and text extraction", "commandrun"]
timestamp: 2026-12-25T20:31:00.883927+00:00
source: agentmemory
session_id: local-d44085bd5163686a4c2c125ba5266f476a870035ed79fecbb6c04083ef6660dc
importance: 2
confidence: 1
---
# Summary

A terminal command was executed to read email message 370225 from the default himalaya email account. The command processed the raw HTML email content through perl filters to strip markup and entities, revealing a Fidelity Investments message about Vanguard funds dated December 25, 2026. The operation completed without errors in approximately 1 second.

## Facts
- Command: himalaya message read --account default 370225 with PATH export to /opt/homebrew/bin
- Output piped through perl to strip HTML tags, convert &nbsp; and &amp; entities, collapse whitespace, remove blank lines, and limit to 20 lines
- Email from Fidelity Investments to DAVEC@MAC.COM, subject: VANGUARD FUNDS Important Information
- Date: Fri, 25 Dec 2026 08:39:15 -0500, Content-Type: text/html charset=UTF-8 quoted-printable
- Command completed successfully (status: ok, duration: 1046ms, no error)
- Task ID: cron:4146a8cc1cca:f381fa9b7c9149b5babac8c1b4dd44fa

## Concepts
- himalaya email client
- terminal command execution
- HTML email parsing and text extraction

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
