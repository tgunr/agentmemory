---
type: CommandRun
title: Himalaya email envelope list filtered by sender
description: Terminal command listing emails matching specific senders via himalaya CLI
resource: agentmemory://observation/obs_my1ji3u8_0bbba63059de
tags: ["himalaya email CLI", "terminal command execution", "grep email filtering", "commandrun"]
timestamp: 2026-12-24T12:30:33.200350+00:00
source: agentmemory
session_id: local-8fcc7fb3658a7b600bf58e8f86b50c153e7a5821420878f8fa9962e7155a0799
importance: 3
confidence: 1
---
# Summary

A terminal command was run to list email envelopes using the himalaya CLI for the default account, limited to 80 results and filtered by grep for specific sender names. The command succeeded and returned 15 matching emails, primarily from Filefinity, Kickstarter, Wefunder, Adapty, and individual senders, providing a snapshot of recent inbound mail for potential processing or archival.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope list --account default -s 80 | grep -Ei "filefinity|FROM|Kickstarter|Wefunder|Tom Bills|Juliann|samhouston|Adapty"
- Exit code 0, status ok, duration 1286ms, no error
- Returned 15 email entries with IDs ranging from 370060 to 370119
- Matched senders include support@filefinity.com (5 entries), Brian Roemmele, Kickstarter Pledges, Wefunder, Adapty Team, Tom Bills, Juliann (IDC Woodcraft), samhouston@smarthub.coop, and others
- Email dates span 2026-12-23 to 2026-12-24

## Concepts
- himalaya email CLI
- terminal command execution
- grep email filtering

_Importance: 3 · Confidence: 1_
