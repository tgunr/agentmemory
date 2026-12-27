---
type: CommandRun
title: himalaya CLI version and account list inspected
description: Terminal command ran himalaya --version and account list
resource: agentmemory://observation/obs_mxzkra8m_c2fe98c8ff3e
tags: ["himalaya email client", "IMAP SMTP account configuration", "command line interface version check", "commandrun"]
timestamp: 2026-12-23T03:30:08.662766+00:00
source: agentmemory
session_id: local-2da4e52215ba5139a962bb42eef0c1b60a2224aa1ab44b118cd38d6a0201f16c
importance: 4
confidence: 1
---
# Summary

A terminal command checked the himalaya email CLI version and listed configured accounts. Himalaya v2.1.0 is installed on macOS aarch64 with multiple backend backends including IMAP, SMTP, and Gmail. Two accounts exist, with "default" set as the default account using IMAP and SMTP.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build: macos aarch64, git revision unknown
- Enabled backends: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Two accounts configured: default (imap, smtp, default=yes) and gmail (imap, smtp)
- Command exit code: 0, no error

## Concepts
- himalaya email client
- IMAP SMTP account configuration
- command line interface version check

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
