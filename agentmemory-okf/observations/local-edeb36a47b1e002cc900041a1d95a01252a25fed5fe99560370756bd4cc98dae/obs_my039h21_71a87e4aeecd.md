---
type: CommandRun
title: Remote himalaya email inspection via SSH on mini.local
description: Listed Gmail Important mailbox envelopes and default Starred/Flagged mailboxes
resource: agentmemory://observation/obs_my039h21_71a87e4aeecd
tags: ["himalaya email CLI", "SSH remote command execution", "Gmail mailbox enumeration", "commandrun"]
timestamp: 2026-12-23T12:08:10.393794+00:00
source: agentmemory
session_id: local-edeb36a47b1e002cc900041a1d95a01252a25fed5fe99560370756bd4cc98dae
importance: 4
confidence: 1
---
# Summary

A terminal command was run over SSH to mini.local to inspect email using the himalaya CLI. It listed envelopes from the Gmail "[Gmail]/Important" mailbox (page 3) and checked the default account for Important-like mailboxes, finding Starred and Flagged. The operation succeeded with exit code 0, surfacing recent email threads and marketing messages from November 2026.

## Facts
- SSH BatchMode connection to mini.local executed himalaya CLI commands
- himalaya envelope list --account gmail -m "[Gmail]/Important" -p 3 -s 25 returned 8 messages
- Messages include Re: Hermes Agent threads from davec@mac.com (Nov 25-26, 2026) and promotional emails from VEVOR, Realmac Software, xTool
- Default account mailboxes matching import/star/flag: Starred and Flagged
- Command completed with exit code 0 in 2059ms, no error

## Concepts
- himalaya email CLI
- SSH remote command execution
- Gmail mailbox enumeration

_Importance: 4 · Confidence: 1_
