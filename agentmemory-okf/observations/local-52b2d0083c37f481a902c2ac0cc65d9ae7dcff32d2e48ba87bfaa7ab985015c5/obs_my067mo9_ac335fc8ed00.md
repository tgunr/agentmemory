---
type: CommandRun
title: Himalaya email envelope search across default and gmail accounts
description: Searched emails after 2026-12-22 ordered by date desc using himalaya CLI
resource: agentmemory://observation/obs_my067mo9_ac335fc8ed00
tags: ["himalaya CLI email search", "envelope search", "terminal command execution", "commandrun"]
timestamp: 2026-12-23T13:30:43.209405+00:00
source: agentmemory
session_id: local-52b2d0083c37f481a902c2ac0cc65d9ae7dcff32d2e48ba87bfaa7ab985015c5
importance: 4
confidence: 1
---
# Summary

Ran a himalaya CLI envelope search across two email accounts for messages after 2026-12-22, ordered by date descending. Successfully returned a list of recent email headers including verification codes, newsletters, security notices, and system cron notifications, with output truncated after several entries.

## Facts
- Tool: terminal, command ran for accounts "default" and "gmail"
- Command: /opt/homebrew/bin/himalaya envelope search --account $a -s 60 -w 200 "after 2026-12-22 order by date desc"
- Output filtered with grep to remove box-drawing lines and cut to 230 chars
- Status: ok, no error, duration 1988ms, task_id cron:4146a8cc1cca:bc945fdc99cf4fc5b3ba735483bcbc67
- Notable emails: X verification codes (370053, 370052, 370049, 370051), USPS Daily Digest 370054, Substack 370048, Kickstarter 370050
- Other emails: Smithery security 370013, Klarna 370012, syncoid cron 370014/370015, Houston Chronicle 370011, Polymaker 370021
- Additional: root syncoid monitoring 370020, USAA debit alert 370023, Fidelity Cohen & Steers 370022, Bill O'Reilly 370017

## Concepts
- himalaya CLI email search
- envelope search
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
