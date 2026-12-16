---
type: CommandRun
title: Read Gmail message via Himalaya
description: Terminal command execution to fetch email details
resource: agentmemory://observation/obs_mxozbwbg_d51c0b685606
tags: ["email headers", "DKIM", "SPF", "ARC authentication", "himalaya mail client", "commandrun"]
timestamp: 2026-12-15T17:32:37.084231+00:00
source: agentmemory
session_id: local-09d6c0e21f217f7800c57657ae100a477782b24084a7cace3b855a17287d4055
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command using the Himalaya mail client to retrieve a specific Gmail message in JSON format. The output contains detailed email headers, including ARC, DKIM, and SPF authentication results for a message from Discord.

## Facts
- Command used: /opt/homebrew/bin/himalaya message read --account gmail 114516 --json
- Recipient: davec@polymicro.net
- Message origin: discord.com (based on ARC/DKIM headers)
- Timestamp: 2026-12-15 07:14:36 -0800 (PST)
- SPF status: softfail for transitioning bounces

## Concepts
- email headers
- DKIM
- SPF
- ARC authentication
- himalaya mail client

_Importance: 3 · Confidence: 1_
