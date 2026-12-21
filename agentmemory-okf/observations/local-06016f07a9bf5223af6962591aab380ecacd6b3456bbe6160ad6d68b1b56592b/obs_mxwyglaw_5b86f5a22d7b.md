---
type: CommandRun
title: himalaya envelope search for emails after 2026-12-19
description: Ran himalaya CLI email search via terminal hook
resource: agentmemory://observation/obs_mxwyglaw_5b86f5a22d7b
tags: ["himalaya CLI", "email envelope search", "terminal command execution", "commandrun"]
timestamp: 2026-12-21T07:30:25.880663+00:00
source: agentmemory
session_id: local-06016f07a9bf5223af6962591aab380ecacd6b3456bbe6160ad6d68b1b56592b
importance: 3
confidence: 1
---
# Summary

A terminal command used himalaya to search email envelopes received after 2026-12-19 with a page size of 60. The command completed successfully in 1.7 seconds and returned a formatted table of recent emails dated 2026-12-20, including senders like ACME DOLL, Product Hunt, and the U.S. Department of Veterans Affairs.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default --page-size 60 "after 2026-12-19"
- Duration: 1695 ms, status: ok, no error
- Task ID: cron:4146a8cc1cca:dd7b046ab5d846f7b36d9d36a2879f33
- Output is a table of email envelopes with ID, flags, subject, from, date, size columns
- Sample results include emails from ACME DOLL, Product Hunt Daily, CL Search Alerts, Military Star, U.S. Department of Veterans Affairs dated 2026-12-20

## Concepts
- himalaya CLI
- email envelope search
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
