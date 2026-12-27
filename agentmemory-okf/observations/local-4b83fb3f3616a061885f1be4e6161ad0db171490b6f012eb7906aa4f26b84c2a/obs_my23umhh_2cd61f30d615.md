---
type: CommandRun
title: List email envelopes with himalaya CLI
description: Ran himalaya --version and envelope list for default account
resource: agentmemory://observation/obs_my23umhh_2cd61f30d615
tags: ["himalaya email CLI", "envelope list", "IMAP/JMAP email client", "commandrun"]
timestamp: 2026-12-24T22:00:09.557530+00:00
source: agentmemory
session_id: local-4b83fb3f3616a061885f1be4e6161ad0db171490b6f012eb7906aa4f26b84c2a
importance: 3
confidence: 1
---
# Summary

A terminal command verified himalaya v2.1.0 installation and listed the 15 most recent email envelopes from the default account. The output shows message IDs, flags, subjects, senders, dates, and sizes for emails received on 2026-12-24. The command completed successfully with exit code 0.

## Facts
- himalaya version v2.1.0 with smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir support on macos aarch64
- Listed 15 email envelopes from default account via himalaya envelope list --page-size 15
- Command exit code 0, no error, duration 1773 ms
- Recent envelopes include subjects from Etsy, Apple, Uber, Robinhood, Polymaker, Kickstarter, PlantSnap, KSGadgets, Tractor Supply, USAA, Nextdoor dated 2026-12-24

## Concepts
- himalaya email CLI
- envelope list
- IMAP/JMAP email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
