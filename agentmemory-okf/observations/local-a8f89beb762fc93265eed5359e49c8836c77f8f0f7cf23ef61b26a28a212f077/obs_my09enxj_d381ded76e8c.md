---
type: discovery
title: Check himalaya CLI version and configured mail accounts
description: Terminal command /opt/homebrew/bin/himalaya --version and account list
resource: agentmemory://observation/obs_my09enxj_d381ded76e8c
tags: ["himalaya CLI mail client", "IMAP", "SMTP", "email accounts", "macOS aarch64", "discovery"]
timestamp: 2026-12-23T15:00:10.279264+00:00
source: agentmemory
session_id: local-a8f89beb762fc93265eed5359e49c8836c77f8f0f7cf23ef61b26a28a212f077
importance: 3
confidence: 1
---
# Summary

Ran himalaya --version and account list to verify the command-line mail client and its configuration. The environment has a functional himalaya binary with IMAP/SMTP support for both a default account and a Gmail account.

## Facts
- himalaya v2.1.0 is installed at /opt/homebrew/bin/himalaya
- Build features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build target: macos aarch64
- Two mail accounts exist: "default" (backends imap, smtp; default=yes) and "gmail" (backends imap, smtp)

## Concepts
- himalaya CLI mail client
- IMAP
- SMTP
- email accounts
- macOS aarch64

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
