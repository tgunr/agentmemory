---
type: CommandRun
title: Verify himalaya installation and envelope listing capability
description: Checking himalaya CLI version and testing IMAP envelope listing
resource: agentmemory://observation/obs_mtd3zim1_7131f6e4d026
tags: ["himalaya CLI", "IMAP envelope listing", "backend configuration", "email client configuration", "commandrun"]
timestamp: 2026-08-28T15:30:54.069515+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_103007
importance: 5
confidence: 1
---
# Summary

The user verified the installation of the himalaya CLI and attempted to list envelopes in the INBOX folder. The command failed because the backend configuration for envelope listing is missing or unsupported, indicating a configuration issue rather than a missing binary.

## Facts
- himalaya version 1.1.0 is installed at /opt/homebrew/bin/himalaya
- Build features include: smtp, wizard, pgp-commands, imap, maildir, sendmail
- The command 'himalaya envelope list --folder INBOX' failed with error: 'feature not available, or backend configuration for this functionality is not set'
- Exit code for the envelope test was 0 despite the application-level error

## Concepts
- himalaya CLI
- IMAP envelope listing
- backend configuration
- email client configuration

_Importance: 5 · Confidence: 1_
