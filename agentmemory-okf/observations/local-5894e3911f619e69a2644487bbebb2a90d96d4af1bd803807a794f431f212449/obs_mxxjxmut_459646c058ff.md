---
type: CommandRun
title: himalaya email search for matching senders
description: Terminal command searched Inbox for emails after 2026-12-18 filtered by keyword list
resource: agentmemory://observation/obs_mxxjxmut_459646c058ff
tags: ["himalaya email client", "email envelope search", "terminal command", "cron task", "email filtering", "commandrun"]
timestamp: 2026-12-21T17:31:32.981992+00:00
source: agentmemory
session_id: local-5894e3911f619e69a2644487bbebb2a90d96d4af1bd803807a794f431f212449
importance: 4
confidence: 1
---
# Summary

A terminal command used himalaya to search the default account Inbox for emails after 2026-12-18, ordered by date descending, and filtered results through grep for a list of specific senders and keywords. The command succeeded and returned a list of matching emails from services such as Costco, GoDaddy, X, Apple, Cloudflare, and others, each with ID, sender, subject, date, and size metadata.

## Facts
- Tool: terminal, command ran /opt/homebrew/bin/himalaya envelope search --account default -m Inbox -s 200 -w 300
- Search query: after 2026-12-18 order by date desc
- Filter keywords included: Apple, Cloudflare, Find My, Instagram, Klarna, Perplexity, Subquadratic, Tangle, X, Veterans, Costco, GoDaddy, Harvey, Nail Gun, PwnCNC, MoreBeer, Valerie, Wikiloc, ACME, AAA Northeast, CL Search, Gift Picks
- Command completed successfully (status: ok, duration: 1540ms, no error)
- Task ID: cron:4146a8cc1cca:8e4e92841afc4085a15f9d0b48f884bd
- Returned emails matched senders including Costco, GoDaddy, X, Gift Picks, Find My, Instagram, Nail Gun Depot, Subquadratic, Apple, Cloudflare, Wikiloc, Harvey Tools, Tangle, Perplexity
- Output includes email IDs, senders, subjects, timestamps, and sizes (e.g., Costco 42.01 KiB, Tangle 122.26 KiB)

## Concepts
- himalaya email client
- email envelope search
- terminal command
- cron task
- email filtering

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
