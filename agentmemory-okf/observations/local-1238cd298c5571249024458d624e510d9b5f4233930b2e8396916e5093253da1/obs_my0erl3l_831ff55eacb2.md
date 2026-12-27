---
type: CommandRun
title: Himalaya Gmail envelope listing via terminal
description: Cron task ran a terminal command to list recent Gmail mailboxes
resource: agentmemory://observation/obs_my0erl3l_831ff55eacb2
tags: ["Himalaya CLI", "email envelope listing", "cron automation", "Gmail", "commandrun"]
timestamp: 2026-12-23T17:30:11.217058+00:00
source: agentmemory
session_id: local-1238cd298c5571249024458d624e510d9b5f4233930b2e8396916e5093253da1
importance: 2
confidence: 1
---
# Summary

A terminal command using the Himalaya mail CLI successfully listed the latest 15 Gmail envelopes for the gmail account. The output contained several email threads, promotional messages, and starred items useful for triage. This routine mailbox snapshot may help identify new or flagged mail.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 15 2>&1 | head -40, with timeout 120s
- Tool completed successfully with exit_code 0 in 854 ms and no error
- Task ID: cron:4146a8cc1cca:4defa88cd85e478b8b7a5d0f63851d11
- Output displayed 15 envelope rows from ID 114961 down to 114943
- Six rows had a star/flag (*): 114961, 114960, 114954, 114952, 114949, and 114946
- Notable messages include two Atomm emails with subject "4 standout 2027 builds + a new pet tool ✨" (IDs 114961 and 114960, 30.48 KiB, 2026-12-23 16:27+00:00), Makera "Real Metal Cuts Start With Better Setup" (114952, 63.56 KiB), Quora Digest "Jessica Alba reprises stripper role Nancy in FIRST stills from Sin City" (114949, 99.46 KiB), and Internxt "An album for someone who won't be at the table" (114946, 64.75 KiB)
- Multiple "Re: Hermes Agent" replies from davec@mac.com appear across IDs 114943 through 114955, and VoIP.ms "Low Balance" is ID 114954

## Concepts
- Himalaya CLI
- email envelope listing
- cron automation
- Gmail

_Importance: 2 · Confidence: 1_
