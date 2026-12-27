---
type: CommandRun
title: Read Gmail message 114605 about Snapmaker Z-offset G-code issue #341
description: Himalaya CLI read of GitHub notification email from Onno Benschop (notifications@github.com)
resource: agentmemory://observation/obs_mxzmy0rp_6f1e6b3b454e
tags: ["himalaya CLI mail client", "GitHub issue notification email", "3D printing G-code Z-offset", "Marlin firmware Z-height offset", "Snapmaker2-Controller", "commandrun"]
timestamp: 2026-12-23T04:31:22.213765+00:00
source: agentmemory
session_id: local-84feabe26f761f2572d6174ea321f96b60a6b2bed2db5e61e82b8f15bf31d5f5
importance: 2
confidence: 1
---
# Summary

A cron-triggered task read Gmail message 114605 via the himalaya CLI, returning a GitHub notification email about Snapmaker2-Controller issue #341. The email shows ITmaze commenting on the proposed read-only G-code command for live Z-offset and referencing a Marlin Z+height offset article as a possible clue, which is relevant to the ongoing feature discussion.

## Facts
- Command used: /opt/homebrew/bin/himalaya message read --account gmail 114605 (exit code 0, no error, duration 766ms)
- Email date: Wed, 16 Dec 2026 14:01:51 -0800; sender Onno Benschop <notifications@github.com>; recipient Snapmaker/Snapmaker2-Controller
- Subject: Re: [Snapmaker/Snapmaker2-Controller] Add read-only G-code command to retrieve current live Z-offset (Issue #341)
- Commenter ITmaze asks whether an article on Marlin Z+height offset gives clues, linking to https://3dprintbeast.com/marlin-z-offset/
- Message ID: <Snapmaker/Snapmaker2-Controller/issues/341/7787186473@github.com>; thread issue #341, comment id 7787186473
- Task ID: cron:4146a8cc1cca:dc186ad8f37945b99bb07ec80d7a0cf4

## Concepts
- himalaya CLI mail client
- GitHub issue notification email
- 3D printing G-code Z-offset
- Marlin firmware Z-height offset
- Snapmaker2-Controller

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
