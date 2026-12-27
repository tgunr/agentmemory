---
type: CommandRun
title: Searched Junk and Gmail Spam mailboxes for recent senders
description: Cron task 4146a8cc1cca: himalaya envelope search after 2026-12-21, tallying subject/sender frequencies
resource: agentmemory://observation/obs_my0aiuc2_86a9b81aabe0
tags: ["himalaya CLI email client", "envelope search", "spam/junk mailbox triage", "awk column parsing with delimiter ┆", "sort uniq counting", "cron task", "commandrun"]
timestamp: 2026-12-23T15:31:24.818966+00:00
source: agentmemory
session_id: local-c10a1e4bbcb3e49965c1e89a82bcca5ae4bce7e10b20ac6a4b285fd4f1caaa75
importance: 3
confidence: 1
---
# Summary

Executed a cron-triggered himalaya email search across the Junk mailbox (default account) and Gmail Spam mailbox, filtering for messages after 2026-12-21 and tallying sender/subject frequencies with awk and sort/uniq. Junk shows recurring bulk senders (Temu, The Flyover, History Facts), while Gmail Spam contains mostly one-off personal and vendor senders. This data likely feeds spam triage or blocklist decisions.

## Facts
- Ran himalaya envelope search --account default --mailbox Junk and --account gmail --mailbox "[Gmail]/Spam", both with --page-size 100 --max-width 400 and filter "after 2026-12-21"; piped field 4 via awk -F'┆' into sort | uniq -c | head -20
- Junk top senders: History Facts (4), The Flyover (3), Temu (3), Heather, GOP Polling (3); then 2 each: printpixel Studio, hooney boost, Your Northridge neighbors, Trending Kickstarters, The California Flyover, Snapmaker, Fabletics, Erection Problems, ConservativeSense.com, ANYTHING FOR SALE OR FREE - MONTGOMERY COUNTY
- Junk single entries included アカウント管理課 (Japanese), Willis Supermarket, VapoCept, VEVOR Home Store, TundraSolutions.com, Trending on Nextdoor
- Gmail Spam all listed at count 1: noel quindon, Shanel Emmerich, Patricia Zuniga, Oswald Rodriguez, Lauren Carpenter, Kreg Tool, Keisha Jackson, Jacob Thomas, Greenlite Holdings, FROM, EZ Auto Sales & Finance (Special Savings), Customer, CashApp Funds Simple Advance, CashApp Advance Funding Solutions, Atlassian
- Both commands exited 0 with no errors; task_id cron:4146a8cc1cca

## Concepts
- himalaya CLI email client
- envelope search
- spam/junk mailbox triage
- awk column parsing with delimiter ┆
- sort uniq counting
- cron task

_Importance: 3 · Confidence: 1_
