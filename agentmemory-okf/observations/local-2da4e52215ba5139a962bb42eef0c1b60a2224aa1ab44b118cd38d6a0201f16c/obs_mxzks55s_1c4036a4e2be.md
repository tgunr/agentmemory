---
type: CommandRun
title: Listed himalaya email envelopes for default and gmail accounts
description: terminal command showing recent mail from two accounts
resource: agentmemory://observation/obs_mxzks55s_1c4036a4e2be
tags: ["himalaya email CLI", "envelope list", "cron email monitoring", "commandrun"]
timestamp: 2026-12-23T03:30:48.736932+00:00
source: agentmemory
session_id: local-2da4e52215ba5139a962bb42eef0c1b60a2224aa1ab44b118cd38d6a0201f16c
importance: 3
confidence: 1
---
# Summary

The terminal ran himalaya to list the six most recent email envelopes from two accounts. The default account is dominated by PVE backup cron notifications from davec@carltontc.com, while the gmail account contains Hermes Agent correspondence and newsletter digests. The command succeeded with no errors.

## Facts
- Ran /opt/homebrew/bin/himalaya envelope list for accounts "default" and "gmail" with page size 6
- Default account (davec@carltontc.com) shows syncoid cron jobs for pve/dpool/alpha/music datasets plus Smithery, Klarna, and Houston Chronicle emails
- Gmail account (davec@mac.com) shows Hermes Agent reply threads plus Ground News and Quora digests
- Command completed with exit code 0, status ok, duration 1429ms

## Concepts
- himalaya email CLI
- envelope list
- cron email monitoring

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
