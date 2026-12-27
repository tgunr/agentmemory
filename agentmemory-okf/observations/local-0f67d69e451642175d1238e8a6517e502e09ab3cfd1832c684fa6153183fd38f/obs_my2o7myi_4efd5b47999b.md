---
type: CommandRun
title: Himalaya CLI v2.1.0 version check and envelope list
description: Terminal command listing default account email envelopes
resource: agentmemory://observation/obs_my2o7myi_4efd5b47999b
tags: ["himalaya email CLI", "envelope list", "command line email client", "commandrun"]
timestamp: 2026-12-25T07:30:09.018823+00:00
source: agentmemory
session_id: local-0f67d69e451642175d1238e8a6517e502e09ab3cfd1832c684fa6153183fd38f
importance: 3
confidence: 1
---
# Summary

A terminal command checked the himalaya email CLI version and listed 20 envelopes from the default account. The output confirms himalaya v2.1.0 is installed on macOS aarch64 with multiple backend/feature flags enabled, and displays recent email metadata including subjects, senders, dates, and sizes.

## Facts
- himalaya v2.1.0 built for macOS aarch64 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command ran: himalaya --version followed by himalaya envelope list --account default --page-size 20
- 20 email envelopes listed with IDs 370208 down to 370193, subjects, senders, dates, and sizes
- Most recent emails dated 2026-12-25 from root, USAA, ROCKLER; senders include Instagram, davec@carltontc.com, Etsy Sellers, The 713 Evening
- Command completed successfully in 2294ms with no error

## Concepts
- himalaya email CLI
- envelope list
- command line email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
