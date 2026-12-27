---
type: CommandRun
title: Himalaya Trash envelope search after 2026-12-20
description: Listing recent trashed emails via himalaya CLI
resource: agentmemory://observation/obs_mxyszj6h_cfe430858491
tags: ["himalaya CLI", "email trash search", "commandrun"]
timestamp: 2026-12-22T14:32:44.249573+00:00
source: agentmemory
session_id: local-a4b5499cbcd9bcac265afae8bf9243181981dfb08c28b8c8362285fe0c3e24f5
importance: 2
confidence: 1
---
# Summary

A cron-triggered himalaya search listed recent Trash emails from 2026-12-21 onward, showing routine retail, shipping, and promotional messages. The result was truncated mid-table, so only partial envelope data is available.

## Facts
- Command: himalaya envelope search --account default -m Trash --page-size 30 "after 2026-12-20"
- 30 emails returned in Trash folder, dated 2026-12-21 to 2026-12-22
- Senders include Amazon.com, FedEx Delivery Manager, Etsy Sellers, DoorDash, D-Wave, Audible, DIY Road Cases Store
- Subjects include order/shipping notifications, FedEx delivery manager profile updates, Etsy seller digests, SEC filing, DoorDash AAdvantage miles promo
- Output truncated at ~15 rows; full list not shown

## Concepts
- himalaya CLI
- email trash search

_Importance: 2 · Confidence: 1_
