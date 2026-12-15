---
type: CommandRun
title: Inspect himalaya installation and configuration
description: Checking version, config, and IMAP connectivity
resource: agentmemory://observation/obs_mtd0qz2x_2f85fdc66259
tags: ["himalaya CLI", "IMAP backend", "SMTP configuration", "TOML configuration", "commandrun"]
timestamp: 2026-08-28T14:00:16.663984+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_090002
importance: 5
confidence: 1
---
# Summary

The user investigated the himalaya CLI tool to verify its version and configuration. The attempt to list envelopes failed because no IMAP backend is configured, which aligns with known limitations mentioned in the config comments regarding the Sent folder.

## Facts
- himalaya version is v1.1.0 installed via Homebrew at /opt/homebrew/bin/himalaya
- Default account configured with email davec@polymicro.net using Gmail SMTP
- SMTP authentication uses a password via an echo command
- IMAP backend error: "cannot list envelopes: feature not available, or backend configuration for this functionality is not set"
- Configuration note indicates himalaya fails when no IMAP backend is set for the Sent folder

## Concepts
- himalaya CLI
- IMAP backend
- SMTP configuration
- TOML configuration

## Files
- `~/.config/himalaya/config.toml`

_Importance: 5 · Confidence: 1_
