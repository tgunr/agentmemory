---
type: CommandRun
title: Check himalaya installation and configuration
description: Verifying presence and configuration path of the himalaya email client
resource: agentmemory://observation/obs_mtpyyse6_269b1c6022d9
tags: ["himalaya email client", "CLI configuration", "TOML", "commandrun"]
timestamp: 2026-09-06T15:31:22.295042+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_103058
importance: 3
confidence: 1
---
# Summary

The system checked for the existence and configuration of the himalaya CLI tool. It confirmed that version 1.1.0 is installed via Homebrew and that a TOML configuration file is present in the default config directory.

## Facts
- himalaya version: v1.1.0
- himalaya binary location: /opt/homebrew/bin/himalaya
- features enabled: smtp, wizard, pgp-commands, imap, maildir, sendmail
- config file detected at ~/.config/himalaya/config.toml
- environment variable HIMALAYA_CONFIG is set to point to config.toml

## Concepts
- himalaya email client
- CLI configuration
- TOML

## Files
- `~/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
