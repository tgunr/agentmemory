---
type: CommandRun
title: Listed 10 Junk-folder emails via himalaya CLI
description: Cron task 4146a8cc1cca:57d10675ab3e4314a1a1c4f273922e99 ran himalaya envelope list on the default account
resource: agentmemory://observation/obs_mxxejwtl_efc9ba211662
tags: ["himalaya CLI", "email mailbox listing", "Junk folder", "terminal command", "spam triage", "commandrun"]
timestamp: 2026-12-21T15:00:54.633691+00:00
source: agentmemory
session_id: local-184cad55fb7d2d2b31b1d877ce8d9a9c9b9b21a12f17e5dd7886995e46c2dbbc
importance: 2
confidence: 1
---
# Summary

A cron task used the himalaya mail client to list the 10 most recent Junk messages for the default account. The listing succeeded and shows mostly marketing and suspicious-looking mail, useful for spam triage or cleanup.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default -m Junk -s 10 2>&1 | tail -14; exit code 0, no errors, duration 1189 ms.
- Returned 10 emails in the default account's Junk folder, IDs 267652–267661, each marked with the `*` flag.
- Senders/subjects include SSA-GOV REPORTS with "Your New Updated Social Security Payment Records is now available" (15.70 KiB), Amazon.com with "Get last-minute gifts" (151.59 KiB, largest), Rocket Money "Your home's value has changed" (107.69 KiB), Temu, Kickstarter Latest, Arduino Official Store, The California Flyover, Styleweave Studio, Your Northridge neighbors, and Magnesium & Knee Pain (25.88 KiB, smallest).
- Message dates span 2026-12-21 06:50-08:00 through 2026-12-21 14:22+00:00.

## Concepts
- himalaya CLI
- email mailbox listing
- Junk folder
- terminal command
- spam triage

_Importance: 2 · Confidence: 1_
