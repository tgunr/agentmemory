---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: Ran terminal command to list recent emails from gmail account
resource: agentmemory://observation/obs_mxwby7yn_9226e0f55ee3
tags: ["himalaya CLI", "email envelope listing", "Gmail account", "commandrun"]
timestamp: 2026-12-20T21:00:17.231869+00:00
source: agentmemory
session_id: local-b2467e248e78f94954ba383770de442808d63a26a7f1b6a91375354b7533feee
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to list recent email envelopes from a Gmail account using the himalaya CLI. The command succeeded in 1042 ms and returned a table of message metadata including IDs, subjects, senders, dates, and sizes, with output piped through tail -30.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 15 2&>1 | tail -30
- Tool: terminal, duration 1042 ms, status ok, no error
- Account: gmail; page size: 15; output piped through tail -30
- Listed emails include IDs 114812 through 114800 with subjects from MyMiniFactory, davec@mac.com (Re: Hermes Agent), Kilo Code receipt, Nextdoor, History, Quora, Microsoft Rewards, VoIP.ms
- Task ID: cron:4146a8cc1cca:69fa1393cb5c4d878e04e2ec2c3fddf9

## Concepts
- himalaya CLI
- email envelope listing
- Gmail account

_Importance: 4 · Confidence: 1_
