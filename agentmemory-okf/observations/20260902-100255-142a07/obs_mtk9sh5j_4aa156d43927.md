---
type: CommandRun
title: Parsed Apple Mail .emlx files for MailServe support correspondence
description: Terminal command read two Sent Messages .emlx files and extracted plain-text bodies
resource: agentmemory://observation/obs_mtk9sh5j_4aa156d43927
tags: ["Apple Mail .emlx parsing", "MIME email extraction", "MailServe license upgrade support", "serial number authentication", "commandrun"]
timestamp: 2026-09-02T15:47:46.516880+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 5
confidence: 1
---
# Summary

A terminal command was used to extract plain-text bodies from two Apple Mail .emlx files in the Sent Messages folder to review MailServe upgrade support emails. The parser successfully retrieved message content but failed to extract headers because it split on the first double newline within the Apple Mail plist header rather than the MIME header/body boundary. The correspondence centers on serial number [REDACTED] and discusses upgrade difficulties, firewall settings, and DNS resolution for mp.polymicro.net.

## Facts
- Command ran in /Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Sent Messages.mbox
- Two .emlx files were parsed: 30510.emlx and 31244.emlx under the 76948943-1228-488C-90DF-AD815F39083F data folder
- Email headers (Date, To, Subject) returned None because the script split on the first double newline inside the Apple Mail plist envelope
- Message 30510 is a customer upgrade inquiry containing software serial number [REDACTED]
- Message 31244 is a multi-part MIME reply thread between Bernard Teo and Dave Carlton about MailServe Snow, mentioning firewall being off and mp.polymicro.net resolving to 66.249.166.10
- Command exited with code 0 and no error

## Concepts
- Apple Mail .emlx parsing
- MIME email extraction
- MailServe license upgrade support
- serial number authentication

## Files
- `/Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Sent Messages.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/0/3/Messages/30510.emlx`
- `/Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Sent Messages.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/1/3/Messages/31244.emlx`

_Importance: 5 · Confidence: 1_
