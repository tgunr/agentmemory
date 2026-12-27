---
type: CommandRun
title: Himalaya email CLI version and account list
description: Terminal command executed: himalaya --version and account list
resource: agentmemory://observation/obs_mxwkiq0u_c6bb28932297
tags: ["email CLI", "himalaya", "IMAP SMTP account configuration", "macOS aarch64", "commandrun"]
timestamp: 2026-12-21T01:00:10.686593+00:00
source: agentmemory
session_id: local-3532813a88c1334014f274fbdfa6598e8d5bd122df50766ed4f8edb5651bb7b7
importance: 3
confidence: 1
---
# Summary

A terminal command checked the version and account configuration of himalaya, an email CLI client. Version 2.1.0 is installed on macOS aarch64 with multiple backend features enabled. Two accounts exist: a default IMAP/SMTP account marked as default, and a Gmail IMAP/SMTP account.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya on macOS aarch64
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Two accounts configured: default (imap, smtp, default=yes) and gmail (imap, smtp)
- Command exit code 0, duration 880ms, no errors

## Concepts
- email CLI
- himalaya
- IMAP SMTP account configuration
- macOS aarch64

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
