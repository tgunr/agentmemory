---
type: CommandRun
title: Verify himalaya installation and configuration
description: Checking binary location, version, and configuration status
resource: agentmemory://observation/obs_mteh9pnh_9cc273b89d66
tags: ["himalaya mail client", "email backend configuration", "CLI tool verification", "commandrun"]
timestamp: 2026-08-29T14:30:30.938577+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_093007
importance: 5
confidence: 1
---
# Summary

The user attempted to verify the installation and functionality of the himalaya mail client. While the binary and config file are present, the envelope listing command failed due to missing backend configuration.

## Facts
- himalaya binary located at /opt/homebrew/bin/himalaya
- himalaya version is v1.1.0 with features: smtp, wizard, pgp-commands, imap, maildir, sendmail
- Configuration file exists at ~/.config/himalaya/config.toml
- Running 'himalaya envelope list' fails with error: 'feature not available, or backend configuration for this functionality is not set'

## Concepts
- himalaya mail client
- email backend configuration
- CLI tool verification

## Files
- `~/.config/himalaya/config.toml`

_Importance: 5 · Confidence: 1_
