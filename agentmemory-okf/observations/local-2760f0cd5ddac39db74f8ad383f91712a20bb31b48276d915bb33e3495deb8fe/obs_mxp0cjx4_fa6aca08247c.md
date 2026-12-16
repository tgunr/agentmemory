---
type: CommandRun
title: List Himalaya accounts
description: Running terminal command to inspect mail account configurations
resource: agentmemory://observation/obs_mxp0cjx4_fa6aca08247c
tags: ["email client configuration", "himalaya CLI", "imap", "smtp", "commandrun"]
timestamp: 2026-12-15T18:01:07.288119+00:00
source: agentmemory
session_id: local-2760f0cd5ddac39db74f8ad383f91712a20bb31b48276d915bb33e3495deb8fe
importance: 2
confidence: 0.9
---
# Summary

The user ran the Himalaya CLI to audit configured email accounts. Two accounts exist: a default account using imap/smtp and a gmail account using imap/smtp.

## Facts
- Command executed: /opt/homebrew/bin/himalaya account list
- Accounts found: 'default' (imap, smtp, default: yes) and 'gmail' (imap, smtp)

## Concepts
- email client configuration
- himalaya CLI
- imap
- smtp

_Importance: 2 · Confidence: 0.9_
