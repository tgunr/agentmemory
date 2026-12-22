---
type: CommandRun
title: himalaya mail envelope listing for default account
description: Ran himalaya v2.1.0 version check and envelope list with page-size 15
resource: agentmemory://observation/obs_mxxeizhw_b3359cead40c
tags: ["himalaya CLI", "mail envelope listing", "IMAP", "cron task", "commandrun"]
timestamp: 2026-12-21T15:00:11.444235+00:00
source: agentmemory
session_id: local-184cad55fb7d2d2b31b1d877ce8d9a9c9b9b21a12f17e5dd7886995e46c2dbbc
importance: 2
confidence: 1
---
# Summary

The agent ran a himalaya CLI command to check the installed mail client version and list recent email envelopes for the default account. The output showed a table of recent messages, mostly marketing, shipping, and verification emails. This confirms the mail tool is functional and provides recent message IDs and subjects for further inspection.

## Facts
- himalaya v2.1.0 built for macOS aarch64 with features smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir.
- Command used /opt/homebrew/bin/himalaya envelope list --account default --page-size 15 with a 120s timeout.
- Latest envelope ID 369873 is a Calpelyx massage cushion message from CoBacker dated 2026-12-21 14:58+00:00, size 18.99 KiB.
- Other recent envelopes include 369872 Trending on Nextdoor, 369871 Optery, 369870 Conservative HQ, 369869 Harbor Freight, 369868 Amazon.com, 369867 Kickstarter Pledges, FedEx messages 369866 through 369863, FedEx verification codes 369862 and 369863, 369860 Snyk, 369858 KSGadgets, and 369857 No Grid Survival Projects.
- Task ID is cron:4146a8cc1cca:57d10675ab3e4314a1a1c4f273922e99 and tool call ID is call_65cc60f345ab710502faeee8.

## Concepts
- himalaya CLI
- mail envelope listing
- IMAP
- cron task

_Importance: 2 · Confidence: 1_
