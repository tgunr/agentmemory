---
type: CommandRun
title: Himalaya CLI help and account list
description: Investigating himalaya command usage and account configuration
resource: agentmemory://observation/obs_mw3m5qdq_0ab2af27f493
tags: ["CLI help", "email client", "himalaya cli", "mail protocols", "commandrun"]
timestamp: 2026-11-05T14:01:02.409068+00:00
source: agentmemory
session_id: local-fdb2decc6e9bdae7cfbd3b82c602bcfafaea29bef444d72b4ed91b255d85127f
importance: 2
confidence: 1
---
# Summary

The user executed help commands for the himalaya CLI to understand the envelope listing functionality and attempted to list configured accounts. This helps identify how to interact with the mail client and which accounts are available.

## Facts
- himalaya envelope list provides a way to list envelopes across different backends.
- Supported backends include imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, and smtp.
- The --account flag allows overriding the default account from the TOML configuration.
- The --backend flag can force a specific protocol for shared commands.

## Concepts
- CLI help
- email client
- himalaya cli
- mail protocols

_Importance: 2 · Confidence: 1_
