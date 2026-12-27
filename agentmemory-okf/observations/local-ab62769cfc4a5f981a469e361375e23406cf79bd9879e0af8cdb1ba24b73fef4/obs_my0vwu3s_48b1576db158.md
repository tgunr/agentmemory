---
type: CommandRun
title: List inbox emails via himalaya CLI
description: Checked himalaya version and fetched latest 25 envelopes from default account
resource: agentmemory://observation/obs_my0vwu3s_48b1576db158
tags: ["email CLI", "himalaya", "inbox triage", "commandrun"]
timestamp: 2026-12-24T01:30:09.640632+00:00
source: agentmemory
session_id: local-ab62769cfc4a5f981a469e361375e23406cf79bd9879e0af8cdb1ba24b73fef4
importance: 2
confidence: 1
---
# Summary

Ran himalaya to check version and list the 25 most recent inbox envelopes. The inbox is dominated by marketing/promotional messages plus automated cron notifications from the user's Proxmox syncoid backups and a CNC forum digest. No actionable or urgent items were apparent in the first page.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya (macOS aarch64, rustls-ring backend)
- Default account inbox contains recent promotional emails (ACME DOLL, Beamer/Softorino, Houston Chronicle, Robinhood, USAA, Cornell Lab, Setapp, Rockler, Military Star)
- Cron job notification emails present from davec@carltontc.com (syncoid-runner cleanup for alpha/documentation and beta/zips datasets)
- Forum summary email from Onefinity CNC Forum present
- Command completed successfully with no errors (status ok, duration 2235ms)

## Concepts
- email CLI
- himalaya
- inbox triage

_Importance: 2 · Confidence: 1_
