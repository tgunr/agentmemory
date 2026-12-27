---
type: CommandRun
title: himalaya email envelope list for Junk and Spam mailboxes
description: Terminal command listing email envelopes via himalaya CLI
resource: agentmemory://observation/obs_my314hik_d5075aaea211
tags: ["himalaya CLI", "email IMAP", "envelope list", "mailbox selection error", "commandrun"]
timestamp: 2026-12-25T13:31:37.004443+00:00
source: agentmemory
session_id: local-11b9a04ba7a0eb5ad7beed320c28cd29280e97191143f9b8c6fa4e431fe6b37e
importance: 3
confidence: 1
---
# Summary

The terminal executed himalaya CLI to list email envelopes from two accounts. The default account's Junk mailbox successfully returned 5 messages dated 2026-12-25, while the gmail account's Spam mailbox failed because that mailbox name is unknown to the IMAP server.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default -m Junk -s 5 and --account gmail -m Spam -s 8
- Default account Junk mailbox returned 5 emails with subjects including FMOL Health, Widowmaker Knife, The Flyover, History Facts, and Trending Kickstarters
- Gmail account Spam mailbox failed with: IMAP SELECT failed: NO Unknown Mailbox: Spam (Failure)
- Exit code was 0 with no outer error; output truncated at 150 characters per command via cut -c1-150

## Concepts
- himalaya CLI
- email IMAP
- envelope list
- mailbox selection error

_Importance: 3 · Confidence: 1_
