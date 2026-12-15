---
type: CommandRun
title: Verify Himalaya installation and config
description: Checking for himalaya binary and configuration files
resource: agentmemory://observation/obs_mx7h3vug_9505f3e0f655
tags: ["himalaya mail client", "terminal diagnostic", "rustls-ring", "commandrun"]
timestamp: 2026-12-03T11:30:25.144456+00:00
source: agentmemory
session_id: local-ca0adc6b774734b52aeb6cb72c85ba3fdace5e4f82b98e223025d9bc7a796252
importance: 3
confidence: 1
---
# Summary

The user executed a diagnostic command to check if the 'himalaya' mail client is installed, its version/features, and its configuration directory. The command confirmed a successful installation on macOS aarch64 with an existing config.toml.

## Facts
- himalaya binary located at /opt/homebrew/bin/himalaya
- himalaya version is v2.1.0
- Build features include: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Configuration file exists at ~/.config/himalaya/config.toml

## Concepts
- himalaya mail client
- terminal diagnostic
- rustls-ring

## Files
- `~/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
