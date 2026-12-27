---
type: CommandRun
title: Searched Apple Mail for PledgeBox references
description: Searched ~/Library/Mail/V10 for PledgeBox and backer order patterns
resource: agentmemory://observation/obs_mtkapt28_0971b081b95d
tags: ["Apple Mail V10 mbox storage", "PledgeBox backer order", "grep email search", "commandrun"]
timestamp: 2026-09-02T16:13:41.595407+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 4
confidence: 1
---
# Summary

Ran a terminal grep search across Apple Mail V10 storage to locate PledgeBox-related emails and backer order number patterns. The search identified one email containing "pledgebox" and extracted a backer order identifier "backer043019", suggesting correspondence about a crowdfunding campaign backer order.

## Facts
- Command searched Apple Mail V10 folder C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F for "pledgebox" (case-insensitive)
- Found 1 PledgeBox match in ./INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/8/2/1/Messages/128425.emlx
- Found backer order pattern "backer043019" matching PledgeBox/BackerKit style
- Command exit code was 0 with no errors

## Concepts
- Apple Mail V10 mbox storage
- PledgeBox backer order
- grep email search

## Files
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/8/2/1/Messages/128425.emlx`

_Importance: 4 · Confidence: 1_
