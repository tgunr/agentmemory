---
type: CommandRun
title: Himalaya spam folder listing failed due to positional folder argument
description: Attempted to list Junk and [Gmail]/Spam envelopes with himalaya
resource: agentmemory://observation/obs_my1pxfz2_4eb0d8d4628b
tags: ["Himalaya CLI", "email envelope listing", "folder argument syntax", "commandrun"]
timestamp: 2026-12-24T15:30:26.462012+00:00
source: agentmemory
session_id: local-8ff5275efd6afdd33f3c3aea068c4458902f2ee1f00694a88f70fc198f60589c
importance: 4
confidence: 1
---
# Summary

The command attempted to retrieve up to 15 recent envelopes from the default account's Junk folder and Gmail's [Gmail]/Spam folder. Both attempts failed because himalaya rejected the folder name as an unexpected positional argument, so no email data was returned.

## Facts
- Command ran `/opt/homebrew/bin/himalaya envelope list --account default Junk -s 15`
- Command ran `/opt/homebrew/bin/himalaya envelope list --account gmail '[Gmail]/Spam' -s 15`
- Both calls failed with "error: unexpected argument" for the folder name
- Himalaya usage indicates `envelope list` does not accept a positional folder argument

## Concepts
- Himalaya CLI
- email envelope listing
- folder argument syntax

_Importance: 4 · Confidence: 1_
