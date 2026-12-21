---
type: CommandRun
title: Himalaya email client version and envelope list
description: Terminal command listing envelopes from default account
resource: agentmemory://observation/obs_mxwhb1kw_a7e42fa83800
tags: ["himalaya email client", "IMAP/JMAP envelope listing", "cron syncoid-runner ZFS datasets", "macOS Homebrew", "commandrun"]
timestamp: 2026-12-20T23:30:13.568988+00:00
source: agentmemory
session_id: local-e730d8df2869652480a5e8db5395f0eb1618628bc861873fe30f3e5a7a5bcb08
importance: 5
confidence: 1
---
# Summary

A terminal command checked the himalaya email client version (v2.1.0 on macOS aarch64) and listed 15 recent email envelopes from the default account. The inbox contains cron job notifications from syncoid-runner managing ZFS datasets alongside various personal and marketing emails. This is an inspection/read-only operation with no errors.

## Facts
- Command: /opt/homebrew/bin/himalaya --version followed by himalaya envelope list --account default --page-size 15
- Himalaya v2.1.0 built for macos aarch64 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- 15 envelopes listed (IDs 369805-369819) from account default
- Emails include cron notifications from root@pve via syncoid-runner for datasets alpha/documentation, beta/zips, beta/3cl, alpha/www
- Other senders include IMDb, USAA, ROCKLER, Kickstarter Pledges, Product Hunt Weekly, Atomm, Bill O'Reilly, MoreBeer!, KSGadgets, PwnCNC
- Task ID: cron:4146a8cc1cca:53cbdc6400894815b491008dbd1973c1, status ok, duration 1596ms

## Concepts
- himalaya email client
- IMAP/JMAP envelope listing
- cron syncoid-runner ZFS datasets
- macOS Homebrew

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
