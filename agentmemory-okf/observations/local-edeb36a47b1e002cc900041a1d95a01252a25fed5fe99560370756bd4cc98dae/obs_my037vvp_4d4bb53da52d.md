---
type: CommandRun
title: SSH command read Fidelity email via himalaya on mini.local
description: Cron task cron:3ab5b1d9245e:4603b3aff5e742cb8fa191b00372567e, call_517c0c952d12bb47733fd446
resource: agentmemory://observation/obs_my037vvp_4d4bb53da52d
tags: ["email parsing", "HTML sanitization", "himalaya email client", "SSH remote command execution", "Fidelity Investments annual report", "commandrun"]
timestamp: 2026-12-23T12:06:56.293010+00:00
source: agentmemory
session_id: local-edeb36a47b1e002cc900041a1d95a01252a25fed5fe99560370756bd4cc98dae
importance: 4
confidence: 1
---
# Summary

A cron-triggered SSH command connected to mini.local and used himalaya to read email message 370022, then extracted and sanitized its HTML body through a Python pipeline. The message was a Fidelity Investments annual report notification for CSRSX dated October 31, 2026. The command completed successfully in 2076ms with exit code 0.

## Facts
- Tool: terminal, command ran via ssh -o BatchMode=yes mini.local
- Read himalaya message 370022 from Inbox, account default, raw output
- Piped through Python email parser to extract text/html body, strip style/script/tags, unescape HTML, collapse whitespace, limit 3000 chars
- Duration 2076 ms, exit code 0, no error
- Email: Fidelity Investments notification, Cohen & Steers Realty Shares Class L (CSRSX) Annual Report, October 31, 2026, Job # K10321, eDelivery enrolled

## Concepts
- email parsing
- HTML sanitization
- himalaya email client
- SSH remote command execution
- Fidelity Investments annual report

_Importance: 4 · Confidence: 1_
