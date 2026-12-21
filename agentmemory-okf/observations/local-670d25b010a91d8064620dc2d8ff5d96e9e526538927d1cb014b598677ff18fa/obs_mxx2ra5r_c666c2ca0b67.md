---
type: CommandRun
title: Himalaya email envelope search for 2026-12-20
description: Terminal executed himalaya CLI to search default account emails by date
resource: agentmemory://observation/obs_mxx2ra5r_c666c2ca0b67
tags: ["himalaya", "email CLI", "envelope search", "terminal command", "commandrun"]
timestamp: 2026-12-21T09:30:43.119550+00:00
source: agentmemory
session_id: local-670d25b010a91d8064620dc2d8ff5d96e9e526538927d1cb014b598677ff18fa
importance: 3
confidence: 1
---
# Summary

A terminal command ran the himalaya email CLI to search envelope headers for the default account on 2026-12-20 with a page size of 60. The command completed successfully in 1683ms and returned a table of emails with IDs, subjects, senders, dates, and sizes, indicating routine email retrieval for that date.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default --page-size 60 date 2026-12-20
- Tool: terminal, status: ok, duration: 1683ms, no error
- Task ID: cron:4146a8cc1cca:a7080c9253f94a86b07240b8396f31f4
- Search returned emails dated 2026-12-20 from senders including ACME DOLL, Product Hunt Daily, Military Star, U.S. Department of Veterans Affairs, AAA Northeast, Anova Culinary, Bill O'Reilly, Klarna, Product Hunt Weekly, Atomm, Brian Roemmele
- Email IDs ranged from 369792 to 369807, sizes 11.74 KiB to 116.71 KiB

## Concepts
- himalaya
- email CLI
- envelope search
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
