---
type: CommandRun
title: Parsed Apple Mail .emlx files for Anker support tickets
description: Extracted bodies from 3 email messages in ~/Library/Mail/V10/
resource: agentmemory://observation/obs_mtk9ssey_96af3f5f69bf
tags: ["Apple Mail .emlx parsing", "email MIME decoding", "Anker/eufyMake customer support tickets", "メール解析 (email parsing)", "commandrun"]
timestamp: 2026-09-02T15:48:01.109714+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 5
confidence: 1
---
# Summary

A Python script was run in Terminal to extract and print the bodies of three Apple Mail .emlx files related to Anker/eufyMake customer support tickets. The script successfully decoded MIME parts and stripped HTML tags, but failed to parse standard email headers because .emlx files prepend an Apple plist header before the email content. The extracted bodies reveal support interactions about device issues, returns, and printer troubleshooting across tickets ANKER-TNL9180702045, ANKER-TNX4302650953, and TNC8802349786.

## Facts
- Command read 3 .emlx files from ~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F using Python email/quopri/re modules
- Ticket ANKER-TNL9180702045 (Sep2): eufyMake support, case forwarded to specialist, contact within 1-2 business days, support center https://support.eufymake.com
- Ticket ANKER-TNX4302650953 (Aug21): Anker support to Dave Carlton, returned printed item delivered 10AUG26, order number requested, service.anker.com, conversation-id 125045
- Ticket TNC8802349786 (Archive Mar30): printer troubleshooting, Medium Clean up to 3 times, Deep Clean once, Factory Reset recommended
- Email headers (Subject, Date, From) parsed as None because .emlx files begin with Apple plist XML before MIME headers; script searched for b'\n\n' to split headers
- Second email body includes plist tail fields: date-last-viewed 0, date-received 1787311830, flags 8590131201, remote-id 6268

## Concepts
- Apple Mail .emlx parsing
- email MIME decoding
- Anker/eufyMake customer support tickets
- メール解析 (email parsing)

## Files
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/8/1/2/Messages/218129.emlx`
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Sent Messages.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/4/1/2/Messages/214892.emlx`
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Archive.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/4/2/1/Messages/124436.emlx`

_Importance: 5 · Confidence: 1_
