---
type: CommandRun
title: Scanned six Apple Mail emlx files for order IDs
description: Terminal parser over a Mail V10 mailbox store extracted body patterns but left headers blank.
resource: agentmemory://observation/obs_mtkanm7h_a3cbb848ce51
tags: ["Apple Mail V10 emlx parsing", "Python email and quopri decoding", "regex-based identifier extraction", "email header inspection", "commandrun"]
timestamp: 2026-09-02T16:11:59.399798+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 3
confidence: 1
---
# Summary

A terminal script parsed six archived Apple Mail messages from a V10 mailbox store to look for order, serial, pledge, and backer identifiers. The Subject, From, and Date headers were empty for every message, while body matching returned only label-like strings order-collapse and order-top-width; three messages contained both and three contained only order-collapse. The command completed successfully, but the empty headers suggest header-based identification may have failed or those fields are absent.

## Facts
- Command ran in /Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F and parsed six .emlx files using Python email, quopri, and re.
- Subject, From, and Date were blank for all six messages.
- Regex body matches produced only order-collapse and order-top-width; no numeric order, serial, or backer IDs were returned.
- INBOX 199463, INBOX 209070, and INBOX 119356 matched both order-collapse and order-top-width.
- INBOX 209345, INBOX 79600, and INBOX 79135 matched only order-collapse.
- Command exited with code 0.

## Concepts
- Apple Mail V10 emlx parsing
- Python email and quopri decoding
- regex-based identifier extraction
- email header inspection

## Files
- `/Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/9/9/1/Messages/199463.emlx`
- `/Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/9/0/2/Messages/209070.emlx`
- `/Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/9/0/2/Messages/209345.emlx`
- `/Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/9/7/Messages/79600.emlx`
- `/Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/9/7/Messages/79135.emlx`
- `/Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/9/1/1/Messages/119356.emlx`

_Importance: 3 · Confidence: 1_
