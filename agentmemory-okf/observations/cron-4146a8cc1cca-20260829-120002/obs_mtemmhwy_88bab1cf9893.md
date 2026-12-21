---
type: CommandRun
title: Checked himalaya v1.1.0 install, config, and triage state
description: Terminal verification of email CLI setup on macOS aarch64
resource: agentmemory://observation/obs_mtemmhwy_88bab1cf9893
tags: ["himalaya CLI email client", "SMTP/IMAP/maildir/sendmail support", "PGP commands", "config.toml configuration", "email triage state tracking", "commandrun"]
timestamp: 2026-08-29T17:00:25.521286+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_120002
importance: 2
confidence: 1
---
# Summary

The terminal command verified the himalaya email CLI installation and its configuration directory on the user's machine. Himalaya v1.1.0 is installed with SMTP, IMAP, maildir, sendmail, PGP, and wizard support, and a config.toml exists. The expected email triage last-run state file was absent, suggesting the triage workflow has not run yet or its state location differs.

## Facts
- himalaya v1.1.0 with features +smtp +wizard +pgp-commands +imap +maildir +sendmail, built for macOS aarch64
- Only file in ~/.config/himalaya/ is config.toml (496 bytes, owner davec, mode 600, created Aug 29 09:31)
- State file /Users/davec/.hermes/email-triage-lastrun.txt does not exist (cat returned No such file or directory)
- Local system time was 2026-08-29T12:00:25 -0500 (UTC-5)

## Concepts
- himalaya CLI email client
- SMTP/IMAP/maildir/sendmail support
- PGP commands
- config.toml configuration
- email triage state tracking

## Files
- `~/.config/himalaya/config.toml`
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 2 · Confidence: 1_
