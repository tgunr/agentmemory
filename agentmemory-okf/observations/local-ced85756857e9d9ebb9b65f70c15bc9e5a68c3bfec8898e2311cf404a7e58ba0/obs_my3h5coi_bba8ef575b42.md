---
type: CommandRun
title: himalaya envelope list command executed
description: Listed 30 emails from default account via himalaya CLI
resource: agentmemory://observation/obs_my3h5coi_bba8ef575b42
tags: ["himalaya CLI email client", "email envelope listing", "IMAP email retrieval", "commandrun"]
timestamp: 2026-12-25T21:00:11.250818+00:00
source: agentmemory
session_id: local-ced85756857e9d9ebb9b65f70c15bc9e5a68c3bfec8898e2311cf404a7e58ba0
importance: 3
confidence: 1
---
# Summary

A terminal command listed email envelopes using the himalaya CLI for the default account, returning 30 emails from December 25, 2026. The output is a table with ID, flags, subject, sender, date, and size columns, showing a mix of personal, shopping, billing, and security notification emails.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 30 2>& | head -60
- Tool call ID: call_4e54352576aaad63463543eb; task ID: cron:4146a8cc1cca:24aead8c46b34493a1fa948384c2f231
- Status: ok, duration 1557ms, no error
- Output shows email IDs 370242 through 370261, all dated 2026-12-25
- Senders include Facebook, DIY Road Cases Store, Northridge Recommendation Posts, Kickstarter Pledges, ACME DOLL, KSGadgets, GoDaddy Renewals, Nextcloud, Canva, VEVOR, Etsy Sellers, Ivy at ReciMe, BackerPilot, CoBacker, Nail Gun Depot, Atomm, EasyBacker, Bill O'Reilly, Tiiny
- Email sizes range from approximately 18 KiB to 161 KiB

## Concepts
- himalaya CLI email client
- email envelope listing
- IMAP email retrieval

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
