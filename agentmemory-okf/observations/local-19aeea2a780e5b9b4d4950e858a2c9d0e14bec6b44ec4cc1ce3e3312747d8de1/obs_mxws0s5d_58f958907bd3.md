---
type: CommandRun
title: Himalaya v2.1.0 version check and email envelope list
description: Terminal command executed successfully via post_tool_call hook
resource: agentmemory://observation/obs_mxws0s5d_58f958907bd3
tags: ["himalaya email client", "IMAP envelope listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-21T04:30:10.561745+00:00
source: agentmemory
session_id: local-19aeea2a780e5b9b4d4950e858a2c9d0e14bec6b44ec4cc1ce3e3312747d8de1
importance: 3
confidence: 1
---
# Summary

Executed a terminal command to check himalaya version and list recent email envelopes. The command completed successfully with exit code 0 in 1941ms, showing himalaya v2.1.0 with multiple backend features enabled and 5 email headers from the default account.

## Facts
- Command: /opt/homebrew/bin/himalaya --version; echo "---"; /opt/homebrew/bin/himalaya envelope list --account default --page-size 5 2>&1 | head -20
- Himalaya version: v2.1.0 on macos aarch64 with features: smtp imap jmap gmail m2dir rustls-ring msgraph maildir pimdir
- Listed 5 recent email envelopes from account default, exit code 0, duration 1941ms
- Sample subjects: FOR RENT!!, See the latest from the topics and members you follow!, Cron <root@pve> syncoid-runner, FedEx Delivery Manager

## Concepts
- himalaya email client
- IMAP envelope listing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
