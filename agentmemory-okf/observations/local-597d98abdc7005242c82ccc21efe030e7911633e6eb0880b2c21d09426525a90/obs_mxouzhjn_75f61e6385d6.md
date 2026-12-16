---
type: CommandRun
title: List Himalaya accounts
description: Running terminal command to check email account configurations
resource: agentmemory://observation/obs_mxouzhjn_75f61e6385d6
tags: ["himalaya cli", "imap", "smtp", "email account configuration", "commandrun"]
timestamp: 2026-12-15T15:30:59.603764+00:00
source: agentmemory
session_id: local-597d98abdc7005242c82ccc21efe030e7911633e6eb0880b2c21d09426525a90
importance: 2
confidence: 1
---
# Summary

The user executed the himalaya CLI to inspect configured email accounts. This confirms the presence of 'default' and 'gmail' accounts and their associated backend protocols.

## Facts
- Command executed: /opt/homebrew/bin/himalaya account list
- Two accounts configured: 'default' (imap, smtp, default) and 'gmail' (imap, smtp)
- The 'default' account is set as the default profile

## Concepts
- himalaya cli
- imap
- smtp
- email account configuration

_Importance: 2 · Confidence: 1_
