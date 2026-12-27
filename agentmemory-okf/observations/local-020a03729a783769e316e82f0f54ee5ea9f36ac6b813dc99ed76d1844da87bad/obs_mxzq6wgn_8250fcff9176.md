---
type: CommandRun
title: Email inbox scan for default and gmail accounts
description: Cron task used himalaya envelope list with sender filtering
resource: agentmemory://observation/obs_mxzq6wgn_8250fcff9176
tags: ["himalaya email CLI", "envelope listing", "shell pipeline filtering", "cron email triage", "commandrun"]
timestamp: 2026-12-23T06:02:15.383038+00:00
source: agentmemory
session_id: local-020a03729a783769e316e82f0f54ee5ea9f36ac6b813dc99ed76d1844da87bad
importance: 3
confidence: 1
---
# Summary

A cron job scanned recent email envelopes across two himalaya accounts and applied broad sender filtering to surface likely non-newsletter messages. The result is a compact inbox digest with a mix of personal, service, and administrative emails.

## Facts
- Command ran in /tmp and queried himalaya envelope list for accounts default and gmail with -s 200.
- Output was parsed with awk -F'┆' to extract fields 4 and 5, sorted unique, filtered by a long grep exclude pattern for newsletters and marketing senders, then limited to 40 lines per account.
- Task id: cron:4146a8cc1cca:be83e34c88484ea09a5752068fc87211
- Default account results included A & D Propane, Aikido Security, Apple, BackerPilot, Clark's Hardwood Lumber Co., Cloudflare, CoBacker, Harvey Tools, Instagram, Internxt, MuseHub, No Grid Survival Projects, Office of Rep. Luttrell, two Optery entries, PwnCNC, SiriusXM, Snyk, and USPS Informed Delivery.
- Gmail results included CTC Phone System, two Microsoft Rewards entries, Nous Research, Onno Benschop, Thingiverse, and paiwakket-git.
- Dates shown range from 2026-12-16 to 2026-12-22, with timestamp offsets including -08:00, -06:00, and +00:00.
- Command completed with exit code 0 and no error message.

## Concepts
- himalaya email CLI
- envelope listing
- shell pipeline filtering
- cron email triage

_Importance: 3 · Confidence: 1_
