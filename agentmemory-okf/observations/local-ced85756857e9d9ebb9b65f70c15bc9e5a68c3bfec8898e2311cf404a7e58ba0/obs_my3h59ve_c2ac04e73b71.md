---
type: CommandRun
title: himalaya version and account list retrieved
description: Terminal command execution result
resource: agentmemory://observation/obs_my3h59ve_c2ac04e73b71
tags: ["himalaya email client", "email account configuration", "IMAP SMTP", "commandrun"]
timestamp: 2026-12-25T21:00:07.610197+00:00
source: agentmemory
session_id: local-ced85756857e9d9ebb9b65f70c15bc9e5a68c3bfec8898e2311cf404a7e58ba0
importance: 4
confidence: 1
---
# Summary

Ran himalaya --version and account list to verify email client installation and account configuration. Himalaya v2.1.0 is installed on macOS aarch64 with multiple backend support. Two accounts are configured: default and gmail, both using IMAP and SMTP backends.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build: macos aarch64 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Two email accounts configured: default (imap+smtp, default=yes) and gmail (imap+smtp)
- Command exit code: 0, duration: 833ms

## Concepts
- himalaya email client
- email account configuration
- IMAP SMTP

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
