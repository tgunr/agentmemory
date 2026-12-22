---
type: CommandRun
title: Email envelope search via himalaya CLI
description: Searched default and Gmail accounts for recent emails after 2026-12-19
resource: agentmemory://observation/obs_mxx71dxy_a7f98a3f85a3
tags: ["himalaya CLI email search", "IMAP envelope listing", "shell command execution", "commandrun"]
timestamp: 2026-12-21T11:30:33.046142+00:00
source: agentmemory
session_id: local-153f1e4b92e2ed4c727db71961a006cded8af9b31b57ba7747cf577613fc6896
importance: 4
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to search email envelopes across a default account and Gmail account, filtering recent messages after mid-December 2026 while excluding common noise senders. The command completed successfully in ~2.3 seconds and returned a table of email headers (ID, flags, subject, from, date, size) dated primarily 2026-12-20.

## Facts
- Tool: terminal, command ran /opt/homebrew/bin/himalaya envelope search for two accounts
- Default account searched after 2026-12-19 with -s 50 limit; Gmail account searched after 2026-12-20 with -s 30 limit
- Grep filters excluded noise senders: Quora, Nextdoor, Microsoft Rewards, Ollama, MyMiniFactory, Kickstarter, GoDaddy, USPS, Re: Hermes Agent, etc.
- Status: ok, duration 2287 ms, task_id cron:4146a8cc1cca:f166f6619b70498b8615311d847a0319
- Sample results include emails from ACME DOLL, CL Search Alerts, Military Star, U.S. Department of Veterans Affairs, AAA Northeast, Anova Culinary, Bill O'Reilly, Klarna, USAA dated 2026-12-20

## Concepts
- himalaya CLI email search
- IMAP envelope listing
- shell command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
