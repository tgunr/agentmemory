---
type: CommandRun
title: Parse Apple Mail .emlx files for keyword-adjacent patterns
description: Extracted body text and matched patterns near order/reward/SN keywords from three email files
resource: agentmemory://observation/obs_mtkautt8_c9bf0424d46e
tags: ["Apple Mail .emlx parsing", "email body extraction", "regex pattern matching", "serial number extraction", "commandrun"]
timestamp: 2026-09-02T16:17:35.844304+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 4
confidence: 1
---
# Summary

A Python script was run to parse Apple Mail .emlx files and extract body text segments containing keywords like order, reward, survey, and SN followed by alphanumeric tokens. The script found repeated "order-color" patterns in two files, "Survey Paul"/"Snapper" in one, and numerous serial-like "SN..." strings in another. Email headers could not be extracted (all None), suggesting .emlx header parsing issues with this approach.

## Facts
- Command parsed three .emlx files under ~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/
- Script used email.message_from_bytes after splitting raw on b'\n\n' to isolate message body
- 3161.emlx matches: order-color, order-radius, Survey Paul, Snapper
- 190248.emlx matches: reward points and numerous SN-prefixed alphanumeric strings
- 89220.partial.emlx matches: repeated order-color patterns
- All email headers (Subject, From, Date) returned None for every file
- Terminal output was truncated at the end of 89220.partial.emlx section

## Concepts
- Apple Mail .emlx parsing
- email body extraction
- regex pattern matching
- serial number extraction

## Files
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Swift.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/3/Messages/3161.emlx`
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/0/9/1/Messages/190248.emlx`
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/9/8/Messages/89220.partial.emlx`

_Importance: 4 · Confidence: 1_
