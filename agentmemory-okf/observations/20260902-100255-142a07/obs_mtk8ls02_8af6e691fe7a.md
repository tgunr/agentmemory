---
type: CommandRun
title: Search Mail V10 for "print head"
description: Case-insensitive recursive grep in ~/Library/Mail/V10
resource: agentmemory://observation/obs_mtk8ls02_8af6e691fe7a
tags: ["recursive grep", "macOS Mail", "emlx", "email search", "commandrun"]
timestamp: 2026-09-02T15:14:34.365522+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 3
confidence: 1
---
# Summary

A recursive case-insensitive grep for "print head" completed successfully in the macOS Mail V10 store. It found the phrase in 15 message files and the Envelope Index, indicating the phrase occurs in email content or mail metadata.

## Facts
- Command: cd ~/Library/Mail/V10; grep -ril "print head" . 2>/dev/null
- Working directory: /Users/davec/Library/Mail/V10
- Exit code: 0
- Found 16 matching paths
- Matches include .emlx messages in INBOX, Save, Deleted Messages, Sent Messages, and [Gmail]/All Mail, plus MailData/Envelope Index
- Two matched messages are .partial.emlx variants

## Concepts
- recursive grep
- macOS Mail
- emlx
- email search

## Files
- `./C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/9/0/2/Messages/209172.emlx`
- `./C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/9/7/Messages/79762.emlx`
- `./C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/7/9/Messages/97775.emlx`
- `./C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/4/1/2/Messages/214578.emlx`
- `./C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/3/1/2/Messages/213569.emlx`
- `./C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/3/5/Messages/53458.emlx`
- `./C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/2/9/Messages/92872.emlx`
- `./C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/5/9/Messages/95152.emlx`
- `./C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Save.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/2/1/Messages/12818.partial.emlx`
- `./C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Deleted Messages.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/3/1/2/Messages/213978.emlx`
- `./C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Deleted Messages.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/2/1/2/Messages/212665.emlx`
- `./C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Sent Messages.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/7/2/Messages/27407.partial.emlx`
- `./C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Sent Messages.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/4/1/2/Messages/214581.emlx`
- `./C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Sent Messages.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/4/1/2/Messages/214637.emlx`
- `./93D09F21-7DC2-4FF3-9332-2C4AE2EE6F54/[Gmail].mbox/All Mail.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/9/0/2/Messages/209187.emlx`
- `./MailData/Envelope Index`

_Importance: 3 · Confidence: 1_
