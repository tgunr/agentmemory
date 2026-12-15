---
type: CommandRun
title: Verify Himalaya installation and accounts
description: Checking version, config path, and configured accounts
resource: agentmemory://observation/obs_mxnwoh5s_53f9c58e2d0d
tags: ["himalaya email client", "imap/smtp configuration", "terminal diagnostics", "commandrun"]
timestamp: 2026-12-14T23:30:38.944594+00:00
source: agentmemory
session_id: local-97bf22a4db696c5ef7315e54e011c6d5f7d9b95f0cdb7c0174c48d3a5e0686f3
importance: 3
confidence: 1
---
# Summary

The user ran a diagnostic command to verify the Himalaya email client installation. The output confirms the binary is in the path, the version is 2.1.0, and two accounts (default and gmail) are configured.

## Facts
- Himalaya version is v2.1.0
- Binary location: /opt/homebrew/bin/himalaya
- Config directory: /Users/davec/.config/himalaya
- Accounts configured: 'default' (imap, smtp) and 'gmail' (imap, smtp)
- Build features include: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir

## Concepts
- himalaya email client
- imap/smtp configuration
- terminal diagnostics

## Files
- `~/.config/himalaya`

_Importance: 3 · Confidence: 1_
