---
type: CommandRun
title: Himalaya envelope list via terminal
description: Listed 60 email envelopes from default account
resource: agentmemory://observation/obs_my2o7xkh_d191459202ed
tags: ["Himalaya email CLI", "terminal command", "email envelope listing", "commandrun"]
timestamp: 2026-12-25T07:30:22.769273+00:00
source: agentmemory
session_id: local-0f67d69e451642175d1238e8a6517e502e09ab3cfd1832c684fa6153183fd38f
importance: 4
confidence: 1
---
# Summary

A terminal command used the Himalaya email CLI to list envelopes from the default account with a page size of 60. The command completed successfully in 1888ms, returning email metadata including IDs, senders, timestamps, and sizes for messages dated December 24-25, 2026.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 60
- Status: ok, duration 1888ms, no error
- Task ID: cron:4146a8cc1cca:24072145036641618c85e9369e3ec88f
- Output shows email IDs 370169-370208 with sender, timestamp, and size fields
- Senders include USAA, Instagram, Apple, Houston Chronicle, VEVOR, Uber, PayPal, and others
- Email timestamps range from 2026-12-24 to 2026-12-25 across multiple timezones

## Concepts
- Himalaya email CLI
- terminal command
- email envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
