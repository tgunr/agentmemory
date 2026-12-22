---
type: CommandRun
title: List himalaya mailboxes for default and gmail accounts
description: Terminal command run from /tmp using himalaya to enumerate folders for two mail accounts
resource: agentmemory://observation/obs_mxxfnr4t_71901ca2b527
tags: ["himalaya CLI mail client", "mailbox folder enumeration", "email account configuration", "commandrun"]
timestamp: 2026-12-21T15:31:53.501284+00:00
source: agentmemory
session_id: local-fc89f24cc7848ea4794a76c0547378cbac69fd9d9cb3ee6f213e3f8712e53bbc
importance: 2
confidence: 1
---
# Summary

The agent ran a himalaya mailbox listing command for two configured mail accounts (default and gmail) and received successful output listing their folders. Because the output was piped through head -20, each mailbox list is partial. This establishes the available folder structure per account for subsequent email operations.

## Facts
- Command used: cd /tmp && /opt/homebrew/bin/himalaya mailbox list --account default 2>&1 | head -20; then same for --account gmail
- Exit code 0 with no error; output captured and truncated by head -20
- default account mailboxes include Sent Items, Lowes, Eufy, Archive, Coupons, DIY/Tools, Returnz, Eviction, HOA, Unsubscribe, Apple Mail To Do, Sent, CNC/DMC, Serials, House, Sent Messages
- gmail account mailboxes include Arrive - Shipments, Deleted Messages, Developer, Developer/Factor, Developer/Xcode, Drafts, Factor, Flagged by Guardio, Gamemonitor, Guardio - Malicious, HAM, HOA, Inbox, Junk, Notes, Playnet

## Concepts
- himalaya CLI mail client
- mailbox folder enumeration
- email account configuration

_Importance: 2 · Confidence: 1_
