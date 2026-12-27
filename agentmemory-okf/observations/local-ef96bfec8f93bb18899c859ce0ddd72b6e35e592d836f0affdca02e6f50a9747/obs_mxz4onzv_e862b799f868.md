---
type: CommandRun
title: Himalaya CLI v2.1.0 version and account listing
description: Terminal command checked Himalaya version and configured mail accounts
resource: agentmemory://observation/obs_mxz4onzv_e862b799f868
tags: ["Himalaya CLI", "email client configuration", "IMAP SMTP", "commandrun"]
timestamp: 2026-12-22T20:00:12.667982+00:00
source: agentmemory
session_id: local-ef96bfec8f93bb18899c859ce0ddd72b6e35e592d836f0affdca02e6f50a9747
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to check the Himalaya CLI version and list configured mail accounts. The output confirms Himalaya v2.1.0 is installed on macOS aarch64 with multiple backend features enabled, and two accounts are configured: a default IMAP/SMTP account and a Gmail IMAP/SMTP account. The command completed successfully with exit code 0.

## Facts
- Command: /opt/homebrew/bin/himalaya --version; /opt/homebrew/bin/himalaya account list 2>&1 | head -20
- Himalaya version: v2.1.0 with features smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build: macos aarch64
- Two accounts configured: default (imap, smtp, default=yes) and gmail (imap, smtp)
- Exit code: 0, no error

## Concepts
- Himalaya CLI
- email client configuration
- IMAP SMTP

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
