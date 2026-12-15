---
type: CommandRun
title: Verify himalaya installation and accounts
description: Checking availability and configuration of the himalaya CLI
resource: agentmemory://observation/obs_mxoewyzo_93d6caf75956
tags: ["himalaya CLI", "imap/smtp", "email client configuration", "commandrun"]
timestamp: 2026-12-15T08:01:08.388674+00:00
source: agentmemory
session_id: local-9a1777c7e4ffe374b2369c30565780244b71c21bd9150edec99e9dfc048166df
importance: 3
confidence: 1
---
# Summary

The system ran commands to locate the himalaya binary, check its version, and list configured accounts. This confirms the tool is present on the macOS aarch64 system and shows the available mail backends.

## Facts
- himalaya is installed at /opt/homebrew/bin/himalaya
- himalaya version is v2.1.0
- himalaya is built with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Two accounts configured: 'default' (imap, smtp) and 'gmail' (imap, smtp)

## Concepts
- himalaya CLI
- imap/smtp
- email client configuration

_Importance: 3 · Confidence: 1_
