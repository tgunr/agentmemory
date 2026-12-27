---
type: CommandRun
title: List himalaya email mailboxes for default and gmail accounts
description: Terminal command listing mailbox IDs and names via /opt/homebrew/bin/himalaya
resource: agentmemory://observation/obs_my3yb9ra_7aade82b34af
tags: ["himalaya CLI", "email mailbox enumeration", "terminal command execution", "commandrun"]
timestamp: 2026-12-26T05:00:40.870489+00:00
source: agentmemory
session_id: local-625607b972730e8b5cbe287442444d975ea16e1318e315fc0c40554fa0606557
importance: 2
confidence: 1
---
# Summary

A terminal command was executed to enumerate mailboxes for two email accounts using the himalaya CLI. The default account returned personal and organizational folders such as Lowes, HOA, and Eviction, while the gmail account returned developer and security-related folders like Developer/Xcode and Guardio - Malicious. The command completed successfully with exit code 0 and no errors.

## Facts
- Command: /opt/homebrew/bin/himalaya mailbox list --account default and --account gmail, output limited to 15 lines each
- Default account mailboxes include: Sent Items, Lowes, Eufy, Archive, Coupons, DIY/Tools, Returnz, Eviction, HOA, Unsubscribe, Apple Mail To Do
- Gmail account mailboxes include: Arrive - Shipments, Deleted Messages, Developer, Developer/Factor, Developer/Xcode, Drafts, Factor, Flagged by Guardio, Gamemonitor, Guardio - Malicious, HAM
- Command exited with code 0, no error, status ok
- Tool call ID: call_8d345de0079e5c91526218cb; task ID: cron:4146a8cc1cca:637f9bac01934cffaac668b7b6f3f44e

## Concepts
- himalaya CLI
- email mailbox enumeration
- terminal command execution

_Importance: 2 · Confidence: 1_
