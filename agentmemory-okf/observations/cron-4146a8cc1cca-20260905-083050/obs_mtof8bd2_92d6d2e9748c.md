---
type: CommandRun
title: Check himalaya version and configuration
description: Verifying installation and account status of the himalaya mail client
resource: agentmemory://observation/obs_mtof8bd2_92d6d2e9748c
tags: ["himalaya mail client", "IMAP", "SMTP", "commandrun"]
timestamp: 2026-09-05T13:31:08.290567+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_083050
importance: 2
confidence: 1
---
# Summary

The user executed a command to check the version, path, and configured accounts for the himalaya mail client. The tool confirmed it is installed via Homebrew and has a default IMAP/SMTP backend configured.

## Facts
- himalaya version is v1.1.0
- Build features include smtp, wizard, pgp-commands, imap, maildir, and sendmail
- Binary location: /opt/homebrew/bin/himalaya
- Default backend is 'default' using IMAP and SMTP

## Concepts
- himalaya mail client
- IMAP
- SMTP

_Importance: 2 · Confidence: 1_
