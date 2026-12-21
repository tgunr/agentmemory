---
type: CommandRun
title: Himalaya version check and envelope listing
description: Terminal command via post_tool_call hook
resource: agentmemory://observation/obs_mxwzivzp_ba809a0f30b7
tags: ["himalaya email CLI", "envelope listing", "macos aarch64", "commandrun"]
timestamp: 2026-12-21T08:00:12.661890+00:00
source: agentmemory
session_id: local-687dd32dc7565f01674a92a53f9cd4c5fbcf8a1d2524036532986551ce116001
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to verify the himalaya email CLI version and list recent envelopes from the default mail account. Himalaya v2.1.0 is running on macOS aarch64 with multiple backend features enabled. The command successfully retrieved 25 recent emails including messages from Ollama, Harbor Freight, FedEx, and cron jobs from a Proxmox server.

## Facts
- Himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya on macOS aarch64
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Ran: himalaya --version; himalaya envelope list --account default --page-size 25
- Command completed successfully in 1485ms with no errors
- Task ID: cron:4146a8cc1cca:c726a9a0ea114d2cb08aec5c4a40cee6
- Most recent email ID 369828 from Ollama dated 2026-12-21 07:59+00:00
- Multiple cron job emails from davec@carltontc.com dated 2026-12-20 visible in output

## Concepts
- himalaya email CLI
- envelope listing
- macos aarch64

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
