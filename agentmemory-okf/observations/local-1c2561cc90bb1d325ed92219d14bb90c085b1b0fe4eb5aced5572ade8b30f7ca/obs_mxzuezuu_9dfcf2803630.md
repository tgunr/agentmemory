---
type: CommandRun
title: Listed email envelopes via himalaya CLI
description: Terminal command listing ~80 email headers from default account
resource: agentmemory://observation/obs_mxzuezuu_9dfcf2803630
tags: ["himalaya email CLI", "email envelope listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-23T08:00:31.494472+00:00
source: agentmemory
session_id: local-1c2561cc90bb1d325ed92219d14bb90c085b1b0fe4eb5aced5572ade8b30f7ca
importance: 4
confidence: 1
---
# Summary

A terminal command successfully executed himalaya to list email envelopes from the default account, returning approximately 80 email headers. The output includes personal correspondence, cron job notifications from a Proxmox system, and marketing/newsletter emails dated December 22-23, 2026.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya envelope list --account default --page-size 100
- Output parsed with awk and limited to 80 lines via head -80
- Status: ok, duration: 1558ms, no error
- Task ID: cron:4146a8cc1cca:1cee8bd5de8c4e3da1f43266c3c25744
- Output columns: FLAGS, DATE, FROM, SUBJECT
- Email dates range from 2026-12-22 to 2026-12-23
- Senders include Fidelity, Polymaker, root, Harbor Freight, Amazon, and various cron/system notifications

## Concepts
- himalaya email CLI
- email envelope listing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
