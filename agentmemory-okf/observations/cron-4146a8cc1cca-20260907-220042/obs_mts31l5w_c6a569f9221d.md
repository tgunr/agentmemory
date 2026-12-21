---
type: discovery
title: himalaya email client discovered and configured
description: CLI email tool installed via Homebrew with IMAP/SMTP account
resource: agentmemory://observation/obs_mts31l5w_c6a569f9221d
tags: ["himalaya CLI email client", "IMAP SMTP account configuration", "Homebrew installation", "discovery"]
timestamp: 2026-09-08T03:01:03.712720+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_220042
importance: 4
confidence: 1
---
# Summary

The user probed for the himalaya CLI email client. It is installed via Homebrew, has a configuration file at ~/.config/himalaya/config.toml, and has a single default account configured with IMAP/SMTP backends. This establishes the email tooling environment available to the agent.

## Facts
- himalaya binary located at /opt/homebrew/bin/himalaya
- Configuration directory ~/.config/himalaya exists containing config.toml (568 bytes, mode 600, owned by davec)
- One account configured: "default" with IMAP and SMTP backends, marked as default
- Command exit code was 0

## Concepts
- himalaya CLI email client
- IMAP SMTP account configuration
- Homebrew installation

## Files
- `/opt/homebrew/bin/himalaya`
- `/Users/davec/.config/himalaya/config.toml`

_Importance: 4 · Confidence: 1_
