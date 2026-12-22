---
type: CommandRun
title: Himalaya envelope search and help inspection
description: Queried default mail account for 2026-12-20 envelopes and reviewed CLI help
resource: agentmemory://observation/obs_mxxfm76z_2a78cd1d130a
tags: ["Himalaya CLI", "email envelope search", "TOML account configuration", "command line help", "commandrun"]
timestamp: 2026-12-21T15:30:41.003484+00:00
source: agentmemory
session_id: local-fc89f24cc7848ea4794a76c0547378cbac69fd9d9cb3ee6f213e3f8712e53bbc
importance: 2
confidence: 1
---
# Summary

The agent inspected the default Himalaya mailbox for envelopes dated 2026-12-20 and checked envelope subcommand usage. Four matching emails were returned, and the help output clarified list/search aliases and account/config options. This provides CLI details for later mail-related operations.

## Facts
- Terminal command exited 0 after 1426 ms with no error; it used /opt/homebrew/bin/himalaya envelope search for account default on 2026-12-20 and then printed envelope help, limiting output with head.
- Search returned four envelopes: ID 369797 from ACME DOLL, subject "Less than a week to go🎄Plus a Free Gift🎁", dated 2026-12-20 15:33+00:00, size 116.71 KiB; ID 369796 from Product Hunt Daily, subject "😸 I made you a mixtape", dated 2026-12-20 15:29+00:00, size 83.42 KiB; ID 369799 from CL Search Alerts, subject "(2 new results) milling machine", dated 2026-12-20 15:49+00:00, size 11.74 KiB; ID 369798 from Military Star, subject "FOUR MORE DAYS to Get EXTRA 10% OFF the Toys Every Child Wants This Season", dated 2026-12-20 15:35+00:00, size 30.08 KiB.
- Envelope help lists subcommands list (alias ls) and search (alias sr), plus help; options include -c/--config for overriding the config path and -a/--account for overriding the account.

## Concepts
- Himalaya CLI
- email envelope search
- TOML account configuration
- command line help

_Importance: 2 · Confidence: 1_
