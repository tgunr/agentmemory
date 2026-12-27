---
type: CommandRun
title: himalaya envelope list retrieves 15 Gmail messages
description: Terminal command listing email envelopes from Gmail account
resource: agentmemory://observation/obs_my07aiw1_0c3bfdfc7add
tags: ["himalaya email CLI", "Gmail envelope listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-23T14:00:57.889654+00:00
source: agentmemory
session_id: local-110f57d629d55910ea800db87fedd0b011fb96e375ca4f28f0b65878edb19ff6
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI email client to list 15 recent email envelopes from a Gmail account. The command completed successfully with exit code 0, showing a mix of personal threads (Hermes Agent replies), newsletters (Quora Digest, Internxt, Harvey Tools), and a security alert from TurnKey GNU/Linux. This demonstrates routine email access via a terminal-based mail user agent.

## Facts
- Command: himalaya envelope list --account gmail --page-size 15
- Tool: terminal, exit_code: 0, status: ok, duration: 904ms
- 15 email envelopes returned with IDs, flags, subjects, senders, dates, and sizes
- Multiple "Re: Hermes Agent" threads from davec@mac.com dated 2026-12-22 to 2026-12-23
- Other senders include Quora Digest, Internxt, Harvey Tools, and TurnKey GNU/Linux
- Some messages flagged with "*" including Sin City stills, album email, holiday thank you, Quora digest, and TurnKey security alert

## Concepts
- himalaya email CLI
- Gmail envelope listing
- terminal command execution

_Importance: 3 · Confidence: 1_
