---
type: CommandRun
title: himalaya email client version check and envelope listing
description: Terminal command inspecting himalaya version and recent email envelopes
resource: agentmemory://observation/obs_mxyv1h9b_37ec38437a6a
tags: ["himalaya email client", "CLI email management", "email envelope listing", "macOS aarch64", "commandrun"]
timestamp: 2026-12-22T15:30:14.303734+00:00
source: agentmemory
session_id: local-02a051927d49a9c985b994726b3f911de48f77897fa3cb36ab6d7b8a3888e486
importance: 4
confidence: 1
---
# Summary

Ran himalaya --version and envelope list to inspect the installed email client and recent messages. Himalaya v2.1.0 is built for macos aarch64 with broad protocol support including IMAP, JMAP, SMTP, and Gmail. The envelope list returned 25 messages from various senders including newsletters and system cron notifications, confirming the client can access the default account.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build target: macos aarch64
- Listed 25 email envelopes from default account using --page-size 25
- Envelopes include marketing emails and system cron notifications from various senders
- Command completed successfully in 2291ms with no errors

## Concepts
- himalaya email client
- CLI email management
- email envelope listing
- macOS aarch64

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
