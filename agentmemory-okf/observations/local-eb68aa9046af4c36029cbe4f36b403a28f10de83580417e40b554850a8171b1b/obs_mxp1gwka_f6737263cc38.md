---
type: CommandRun
title: Search email envelopes via Himalaya CLI
description: Querying Gmail for recent notifications from specific services
resource: agentmemory://observation/obs_mxp1gwka_f6737263cc38
tags: ["CLI email management", "himalaya", "email envelope search", "commandrun"]
timestamp: 2026-12-15T18:32:29.914197+00:00
source: agentmemory
session_id: local-eb68aa9046af4c36029cbe4f36b403a28f10de83580417e40b554850a8171b1b
importance: 3
confidence: 1
---
# Summary

The user executed a search for specific service notifications via the Himalaya CLI. The results indicate critical account-related events including an Atlassian admin access change, an iAd Workbench access termination, and a Discord account deletion warning.

## Facts
- Command used: himalaya envelope search --account gmail
- Filter criteria: after 2026-12-14 and from (gitguardian, huggingface, discord, iadworkbench, or atlassian)
- Found 4 relevant envelopes: Atlassian (DevOps/Admin), iAd Workbench (Account Termination), Atlassian (Org admin access), and Discord (Account deletion warning)

## Concepts
- CLI email management
- himalaya
- email envelope search

_Importance: 3 · Confidence: 1_
