---
type: CommandRun
title: Listed INBOX emails via himalaya CLI
description: Cron task read up to 30 latest messages from the default account's INBOX
resource: agentmemory://observation/obs_mxxdgmag_524e0adf59d9
tags: ["Himalaya email CLI", "envelope list", "INBOX mail metadata", "cron automation", "commandrun"]
timestamp: 2026-12-21T14:30:21.400225+00:00
source: agentmemory
session_id: local-12829d32f6cbb87474c57715014ab923ffedd6514da111790c40c255ece1f607
importance: 2
confidence: 1
---
# Summary

The agent ran a read-only Himalaya mail command to inspect the default account's INBOX, retrieving a table of recent message metadata such as ID, flags, subject, sender, date, and size. The listing shows a mix of automated service mail, promotions, and cron cleanup reports, but the output was truncated before the full 30-message set could be seen.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default -m INBOX -s 30 -w 200 2>&1
- Command completed successfully in about 1309 ms with no error
- INBOX listing includes recent mail IDs from 369865 downward, including FedEx profile/verification messages (369865, 369864, 369863, 369862), an Inactive Snyk Free plan notice (369860), a Robinhood promotion (369856), and a USPS Informed Delivery daily digest (369851, 708.44 KiB)
- Two cron cleanup notifications from davec@carltontc.com reference syncoid-runner --cleanup for datasets rpool/ROOT/pve-1 and beta/design (IDs 369854 and 369853)
- The tool output was truncated after the first several rows of the mail table

## Concepts
- Himalaya email CLI
- envelope list
- INBOX mail metadata
- cron automation

_Importance: 2 · Confidence: 1_
