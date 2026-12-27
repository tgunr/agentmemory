---
type: CommandRun
title: List Himalaya mailboxes for gmail and default accounts
description: Command completed successfully with mailbox tables
resource: agentmemory://observation/obs_my1r18zu_a5b946c1b203
tags: ["Himalaya CLI", "mailbox listing", "email accounts", "commandrun"]
timestamp: 2026-12-24T16:01:23.658347+00:00
source: agentmemory
session_id: local-d2acf493ff7a6080c7995747f45c5b54a53071f8d1427376844bce853327df42
importance: 2
confidence: 1
---
# Summary

The command successfully retrieved mailbox listings for two Himalaya accounts. The displayed results are partial due to the head limit, but include a range of custom and standard mailboxes for each account.

## Facts
- Command ran `/opt/homebrew/bin/himalaya mailbox list --account gmail` and `--account default`, with output piped through `head -20`.
- Exit code was 0 and no error was returned.
- Gmail output showed mailboxes including Arrive - Shipments, Deleted Messages, Developer, Developer/Factor, Developer/Xcode, Drafts, Factor, Flagged by Guardio, Gamemonitor, Guardio - Malicious, HAM, HOA, Inbox, Junk, Notes, and Playnet.
- Default output showed mailboxes including Sent Items, Lowes, Eufy, Archive, Coupons, DIY/Tools, Returnz, Eviction, HOA, Unsubscribe, Apple Mail To Do, Sent, CNC/DMC, Serials, House, and Sent Messages.
- Both outputs were truncated by `head -20`, so the lists may not be exhaustive.

## Concepts
- Himalaya CLI
- mailbox listing
- email accounts

_Importance: 2 · Confidence: 1_
