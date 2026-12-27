---
type: CommandRun
title: Parse Apple Mail .emlx files for eufyMake order and care emails
description: Six .emlx messages parsed; headers returned None due to emlx byte-count format
resource: agentmemory://observation/obs_mtk9pyjc_60f830754ec4
tags: ["Apple Mail emlx parsing", "eufyMake UV Printer E1 orders", "Care reward redemption", "commandrun"]
timestamp: 2026-09-02T15:45:49.075941+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to extract details from six Apple Mail .emlx files covering eufyMake Care rewards and multiple UV printer orders. The parsing approach lost RFC822 headers, but body snippets still revealed order numbers, delivery/shipping statuses, and product names. A corrected emlx parser (stripping the leading byte count) would recover Subject/Date/From.

## Facts
- Command read six .emlx files under ~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F (Save/INBOX/Orders mailboxes)
- Subject, Date, and From fields all returned None for every message because parsing skipped the emlx byte-count header incorrectly
- Save 108989: "Thanks for Backing E1. Claim your eufyMake Care Reward Today"
- Inbox 112086: "Kind Reminder: Only 26 Days to redeem your eufyMake Care!"
- Inbox 128559 and 128478: orders R01060152691S and R01060153629S delivered Apr 10, eufyMake Ink and Cleaning Cartridge Kit for UV Printer E1
- Inbox 199647: order R01060172419S shipped Jun 27, eufyMake UV Ink Cartridge Kit (W Flexible) for UV Printer E1
- Orders 147419: order R01060153862S all shipped May 16, includes UV Ink Cartridges (CMYKWG, W, G) and UV-DTF printing films

## Concepts
- Apple Mail emlx parsing
- eufyMake UV Printer E1 orders
- Care reward redemption

## Files
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Save.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/8/0/1/Messages/108989.emlx`
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/2/1/1/Messages/112086.emlx`
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/8/2/1/Messages/128559.emlx`
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/8/2/1/Messages/128478.emlx`
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/9/9/1/Messages/199647.emlx`
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Orders.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/7/4/1/Messages/147419.emlx`

_Importance: 4 · Confidence: 1_
