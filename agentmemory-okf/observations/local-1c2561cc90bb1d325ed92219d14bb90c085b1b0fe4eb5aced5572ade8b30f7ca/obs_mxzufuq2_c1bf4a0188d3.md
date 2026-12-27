---
type: CommandRun
title: List himalaya mailboxes for default and gmail accounts
description: Terminal command listing IMAP mailboxes via himalaya CLI
resource: agentmemory://observation/obs_mxzufuq2_c1bf4a0188d3
tags: ["himalaya CLI", "IMAP mailbox listing", "email client configuration", "メールボックス一覧", "commandrun"]
timestamp: 2026-12-23T08:01:11.498877+00:00
source: agentmemory
session_id: local-1c2561cc90bb1d325ed92219d14bb90c085b1b0fe4eb5aced5572ade8b30f7ca
importance: 2
confidence: 1
---
# Summary

A terminal command was executed to list IMAP mailboxes using the himalaya CLI for both the default and gmail email accounts. Both commands completed successfully (exit code 0) and returned tables of mailbox names, revealing shared folders like HOA, Serials, and Sent Messages across accounts.

## Facts
- Tool: terminal, exit code 0, duration 1908ms, status ok
- Command: /opt/homebrew/bin/himalaya mailbox list --account default and --account gmail, piped through head -25
- Default account mailboxes: Sent Items, Lowes, Eufy, Archive, Coupons, DIY/Tools, Returnz, Eviction, HOA, Unsubscribe, Apple Mail To Do, Sent, CNC/DMC, Serials, House, Sent Messages, Notes/Playnet, Rocketbook, Netdata, Real Estate, Texas
- Gmail account mailboxes: Arrive - Shipments, Deleted Messages, Developer, Developer/Factor, Developer/Xcode, Drafts, Factor, Flagged by Guardio, Gamemonitor, Guardio - Malicious, HAM, HOA, Inbox, Junk, Notes, Playnet, Receipts, Sent Messages, Serials, Unroll.me, Unsunscribe
- Task ID: cron:4146a8cc1cca:1cee8bd5de8c4e3da1f43266c3c25744

## Concepts
- himalaya CLI
- IMAP mailbox listing
- email client configuration
- メールボックス一覧

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
