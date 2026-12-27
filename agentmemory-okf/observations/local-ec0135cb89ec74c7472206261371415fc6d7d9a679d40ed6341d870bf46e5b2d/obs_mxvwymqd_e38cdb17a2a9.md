---
type: CommandRun
title: himalaya envelope list displays 18 email messages
description: Terminal command listing email envelopes from default account
resource: agentmemory://observation/obs_mxvwymqd_e38cdb17a2a9
tags: ["himalaya email client", "envelope listing", "cron job emails", "newsletter digests", "commandrun"]
timestamp: 2026-12-20T14:00:42.131222+00:00
source: agentmemory
session_id: local-ec0135cb89ec74c7472206261371415fc6d7d9a679d40ed6341d870bf46e5b2d
importance: 2
confidence: 1
---
# Summary

A terminal command was run to list 18 email envelopes using the himalaya email client from the default account. The output shows a mix of automated cron job notifications and consumer newsletters/marketing emails, all dated 2026-12-20, with one message flagged. This is a routine read operation for email enumeration.

## Facts
- Command executed: himalaya envelope list -a default -s 18 -w 180
- Account: default; message limit: 18; display width: 180 columns
- Message IDs range from 369769 to 369786, all dated 2026-12-20
- Message 369786 has flag '*'; senders include davec@carltontc.com, Valerie at ReciMe, BackerHome, Kickstarter Pledges, Tangle, Medium Daily Digest, The 713 Morning | Houston Chronicle, Kickstargogo, Internxt, Harvey Tools, Amazon.com
- Content includes cron job notifications from davec@carltontc.com and various marketing/newsletter emails
- Message sizes range from approximately 9.52 KiB to 131.85 KiB; output truncated after 18 rows

## Concepts
- himalaya email client
- envelope listing
- cron job emails
- newsletter digests

_Importance: 2 · Confidence: 1_
