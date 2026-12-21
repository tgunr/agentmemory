---
type: CommandRun
title: Searched Apple Mail for backer and Eufy serial/order references
description: Searched ~/Library/Mail/V10 under UUID C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F
resource: agentmemory://observation/obs_mtk9kbkt_a110de9f1c98
tags: ["Apple Mail V10 emlx search", "Eufy serial number extraction", "grep pattern matching", "commandrun"]
timestamp: 2026-09-02T15:41:26.043464+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 5
confidence: 1
---
# Summary

Ran grep searches against Apple Mail V10 storage to locate emails mentioning "backer" and to extract order/serial-number patterns from Eufy-related mailboxes. The search identified multiple message files in Archive and INBOX containing "backer", and a list of SN-prefixed tokens from the Eufy inbox, likely serial numbers for product support or warranty lookups.

## Facts
- Searched for "backer" case-insensitively in mailbox UUID C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F, filtered by INBOX/Archive/Eufy
- Found 10 .emlx/.partial.emlx files containing "backer" across Archive.mbox and INBOX.mbox under subfolder 76948943-1228-488C-90DF-AD815F39083F
- Searched INBOX.mbox and Eufy.mbox for patterns: order with 6+ digits, SN followed by alphanumeric, serial with 6+ digits
- Extracted unique SN-like tokens from Eufy inbox: SN JAGC, SN0, SN00, SN00Q7, SN01, SN021, SN02D, SN03, SN03V, SN04, SN05, SN055, SN06, SN08, SN09EHN, SN09Z, SN0B, SN0B4, SN0D, SN0DH, SN0E85, SN0F, SN0FRW, SN0FYOV, SN0J, SN0JL, SN0K, SN0KO, SN0L5, SN0L7
- Command exit code: 0

## Concepts
- Apple Mail V10 emlx search
- Eufy serial number extraction
- grep pattern matching

## Files
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Archive.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/4/2/1/Messages/124436.emlx`
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/9/8/Messages/89899.emlx`
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/9/8/Messages/89220.partial.emlx`
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/0/4/1/Messages/140235.emlx`
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/7/0/1/Messages/107611.emlx`
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/7/1/2/Messages/217200.emlx`
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/6/0/2/Messages/206592.partial.emlx`
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/6/1/1/Messages/116635.emlx`
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/6/1/2/Messages/216339.emlx`
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/6/1/2/Messages/216944.emlx`

_Importance: 5 · Confidence: 1_
