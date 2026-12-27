---
type: CommandRun
title: Extracted email headers from 8 Apple Mail .emlx files
description: Searched eufyMake-related mailbox for Subject/From/To/Date headers
resource: agentmemory://observation/obs_mtk8m0eh_853cc98f9e40
tags: ["Apple Mail .emlx file format", "MIME encoded-word headers (Base64/Quoted-Printable)", "eufyMake E1 Kickstarter project updates", "grep header extraction from mailbox", "commandrun"]
timestamp: 2026-09-02T15:14:45.254879+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 5
confidence: 1
---
# Summary

A terminal command extracted message headers from eight Apple Mail .emlx files in the user's INBOX.mbox. The emails reveal correspondence about the eufyMake E1 3D-texture UV printer from Kickstarter, eufyMake/eufylife, plus Amazon order confirmations and a Snapmaker summary. Dates span June 2025 through August 2026, with some subjects encoded in MIME encoded-word format.

## Facts
- Ran grep -aiE for Subject, From, To, Date headers across 8 .emlx files in ~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F
- Exit code 0; all 8 files read successfully
- Emails are addressed to davec@mac.com
- Senders include eufyMake/eufylife (newsletter@news.eufylife.com, requests+us.eufymake.com@judge.me), Amazon.com, Kickstarter, Snapmaker
- Multiple messages concern eufyMake E1 personal 3D-texture UV printer, including Kickstarter project updates #6 and #13
- Message dates range from Sat, 28 Jun 2025 to Thu, 20 Aug 2026
- Some Subject headers are Base64 or Quoted-Printable encoded (UTF-8)

## Concepts
- Apple Mail .emlx file format
- MIME encoded-word headers (Base64/Quoted-Printable)
- eufyMake E1 Kickstarter project updates
- grep header extraction from mailbox

## Files
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/9/0/2/Messages/209172.emlx`
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/9/7/Messages/79762.emlx`
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/7/9/Messages/97775.emlx`
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/4/1/2/Messages/214578.emlx`
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/3/1/2/Messages/213569.emlx`
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/3/5/Messages/53458.emlx`
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/2/9/Messages/92872.emlx`
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/5/9/Messages/95152.emlx`

_Importance: 5 · Confidence: 1_
