---
type: CommandRun
title: Searched Apple Mail for E1/eufy order confirmations and Kickstarter backer emails
description: grep over ~/Library/Mail/V10 mbox and specific .emlx files
resource: agentmemory://observation/obs_mtk9kurv_81fd0d45bf2f
tags: ["Apple Mail mbox/emlx search", "order confirmation email tracking", "Kickstarter backer update", "E1/eufy product correspondence", "commandrun"]
timestamp: 2026-09-02T15:41:50.920338+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 5
confidence: 1
---
# Summary

Ran a terminal grep across Apple Mail storage to locate order confirmations tied to E1/eufy and to inspect two specific backer emails. Results show multiple Shopify-sourced E1 order emails, an Etsy shipping notification with order number 495696, and a Kickstarter project update about the eufyMake E1 product. This matters for tracking order history and backer communications related to the E1 device.

## Facts
- Searched INBOX.mbox and Eufy.mbox under account C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F for E1/order patterns
- Found Shopify order emails with Message-IDs like E1020005-* and BME Mailer X-Mailer headers
- Found order_shipped_Email template references with redirect_link and msg_id parameters
- Etsy email 121155.emlx (Mar 23, 2026): subject about USPS order, contains order number 495696
- Kickstarter email 83163.emlx (Oct 27, 2025): "Project Update #12: eufyMake E1: the First Personal 3D-Texture UV" from no-reply@kickstarter.com

## Concepts
- Apple Mail mbox/emlx search
- order confirmation email tracking
- Kickstarter backer update
- E1/eufy product correspondence

## Files
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox`
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Eufy.mbox`
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/1/2/1/Messages/121155.emlx`
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/3/8/Messages/83163.emlx`

_Importance: 5 · Confidence: 1_
