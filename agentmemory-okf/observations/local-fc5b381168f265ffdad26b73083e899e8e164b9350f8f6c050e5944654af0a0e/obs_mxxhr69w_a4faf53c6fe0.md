---
type: CommandRun
title: Gmail envelope search after 2026-12-19
description: Himalaya CLI listing recent Gmail messages via terminal; output truncated at 100 lines.
resource: agentmemory://observation/obs_mxxhr69w_a4faf53c6fe0
tags: ["Himalaya CLI", "Gmail mailbox search", "envelope search", "terminal piping", "email triage", "commandrun"]
timestamp: 2026-12-21T16:30:32.324807+00:00
source: agentmemory
session_id: local-fc5b381168f265ffdad26b73083e899e8e164b9350f8f6c050e5944654af0a0e
importance: 2
confidence: 1
---
# Summary

A Himalaya Gmail envelope search retrieved recent messages after 2026-12-19 and returned a truncated table of 80-message page results. The list includes mixed personal, promotional, and account-risk notifications, with several duplicate Gmail messages. This observation provides a recent mail inventory for triage or follow-up.

## Facts
- Ran /opt/homebrew/bin/himalaya envelope search --account gmail --page-size 80 "after 2026-12-19" 2>&1 | head -100.
- Command completed in 1761 ms with status ok and no error.
- Output is a mailbox table with columns ID, FLAGS, SUBJECT, FROM, DATE, and SIZE, truncated after row 114838.
- Most recent row is ID 114851, "My car is covered in his blood and I prayed..." from Trending on Nextdoor at 2026-12-21 16:11+00:00, 98.50 KiB.
- ID 114849 is "Re: Hermes Agent" from davec@mac.com at 2026-12-21 09:32-06:00, 10.81 KiB.
- Google Payments includes duplicate payment confirmations IDs 114847/114848 for 9806-2782-8454 at 21.73/21.75 KiB, removal as a Google payments user for DAVID ALAN CARLTON (ID 114846, 36.22 KiB), and changed Google payments user info (ID 114845, 39.39 KiB).
- Atomm has duplicate "2027 wood builds, gift tools & Week 2 prizes" emails IDs 114844/114843, both 45.03 KiB.
- Google Cloud/Firebase items are ID 114841 "Your Project: My First Project is at risk of suspension" (19.88 KiB) and ID 114842 warning that billing account 0195AE-0A2C7D-ECD4BC is past due or has invalid payment information (20.24 KiB).
- ID 114840 is a Quora Digest about why "mother" is spelled differently in the U.S. vs UK, 97.66 KiB; row 114838 is truncated and begins "Google Pa".

## Concepts
- Himalaya CLI
- Gmail mailbox search
- envelope search
- terminal piping
- email triage

_Importance: 2 · Confidence: 1_
