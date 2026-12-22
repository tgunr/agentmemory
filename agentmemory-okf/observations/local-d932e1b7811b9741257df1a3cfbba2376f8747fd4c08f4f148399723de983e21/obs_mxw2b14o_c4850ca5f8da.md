---
type: CommandRun
title: himalaya v2.1.0 version check and email envelope listing
description: Terminal command listing iCloud and Gmail email envelopes
resource: agentmemory://observation/obs_mxw2b14o_c4850ca5f8da
tags: ["himalaya email client", "IMAP", "JMAP", "envelope list", "commandrun"]
timestamp: 2026-12-20T16:30:18.744252+00:00
source: agentmemory
session_id: local-d932e1b7811b9741257df1a3cfbba2376f8747fd4c08f4f148399723de983e21
importance: 4
confidence: 1
---
# Summary

A terminal command verified himalaya v2.1.0 and enumerated email envelopes from two accounts (default iCloud and gmail). The output confirms multi-backend email support and displays recent iCloud message metadata including subjects, senders, timestamps, and sizes.

## Facts
- himalaya v2.1.0 located at /opt/homebrew/bin/himalaya, built for macos aarch64
- Compiled features include smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command listed envelopes for default (iCloud) and gmail accounts with page-size 30
- Terminal command completed successfully in 3201ms with no errors
- iCloud account shows recent emails from senders including EasyBacker, GoDaddy, Perplexity, U.S. Department of Veterans Affairs
- Task ID: cron:4146a8cc1cca:6dada757107143288c5107f2c14948ee

## Concepts
- himalaya email client
- IMAP
- JMAP
- envelope list

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
