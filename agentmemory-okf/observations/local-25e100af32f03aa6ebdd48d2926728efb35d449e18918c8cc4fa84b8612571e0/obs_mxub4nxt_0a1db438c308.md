---
type: CommandRun
title: Read Shopify billing email via himalaya CLI
description: Gmail INBOX message 114734, Carlton Crafted Dec 2026 bill
resource: agentmemory://observation/obs_mxub4nxt_0a1db438c308
tags: ["himalaya email CLI", "Shopify billing", "Gmail IMAP", "terminal command execution", "commandrun"]
timestamp: 2026-12-19T11:01:45.905870+00:00
source: agentmemory
session_id: local-25e100af32f03aa6ebdd48d2926728efb35d449e18918c8cc4fa84b8612571e0
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to read message 114734 from the Gmail INBOX. The message was a Shopify billing receipt for the Carlton Crafted store, confirming a $41.57 USD charge on December 19, 2026, including subscription and Texas taxes. The operation succeeded with no errors.

## Facts
- Executed: /opt/homebrew/bin/himalaya message read --account gmail -m INBOX 114734
- Email from Shopify Billing <billing@shopify.com> to davec@carltoncrafted.com
- Subject: Dec 19, 2026 bill for Carlton Crafted
- Total charged: $41.57 USD ($39.00 subscription + $1.95 TX State Tax + Montgomery County emergency services tax)
- Billing cycle: DEC 19, 2026; invoice ID 644203878
- Command completed successfully: exit code 0, duration 1187ms

## Concepts
- himalaya email CLI
- Shopify billing
- Gmail IMAP
- terminal command execution

_Importance: 3 · Confidence: 1_
