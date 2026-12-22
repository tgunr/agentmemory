---
type: CommandRun
title: himalaya v2.1.0 version check and email envelope list
description: Terminal command run via post_tool_call hook
resource: agentmemory://observation/obs_mxxulojs_bff317725ec5
tags: ["himalaya", "email CLI client", "envelope list", "macOS", "commandrun"]
timestamp: 2026-12-21T22:30:11.080704+00:00
source: agentmemory
session_id: local-165dd118d87fbf1f701bb8df20afa7f541c2f5ddc8d7e89c1699dccb9878f525
importance: 3
confidence: 1
---
# Summary

A terminal command executed himalaya --version and envelope list to inspect the default email account. Himalaya v2.1.0 is built for macOS aarch64 with SMTP, IMAP, JMAP, Gmail, maildir, and other backend support. The output displayed recent email headers from senders including Prime Video, Amazon, cron jobs, and FedEx.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya on macOS aarch64
- Supported features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command: /opt/homebrew/bin/himalaya --version; /opt/homebrew/bin/himalaya envelope list --account default --page-size 20 &>1 | head -40
- Listed email envelopes from default account including Prime Video, Amazon.com, davec@carltontc.com cron jobs, FedEx Delivery Manager
- Task ID: cron:4146a8cc1cca:232bb1b87ce745c9ba2da1cb8b3b6cb2; Tool call ID: call_2d4f287ac6110002c836b54b
- Command completed successfully (status: ok, duration: 2270ms)

## Concepts
- himalaya
- email CLI client
- envelope list
- macOS

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
