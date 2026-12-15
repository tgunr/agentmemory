---
type: discovery
title: Environment Audit: Himalaya and Hermes Configurations
description: Checking for mail client binaries and configuration paths
resource: agentmemory://observation/obs_mtcs7egw_1bb1519457d2
tags: ["mail client configuration", "environment auditing", "hermes profiles", "discovery"]
timestamp: 2026-08-28T10:01:06.559034+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_050043
importance: 3
confidence: 1
---
# Summary

The command audited the system for the presence of the 'himalaya' mail client and the 'hermes' configuration structure. It successfully identified the installation paths and various profile directories used by the hermes agent.

## Facts
- himalaya binary is located at /opt/homebrew/bin/himalaya
- himalaya config is at /Users/davec/.config/himalaya/config.toml
- Hermes mail/imap related files found in /Users/davec/.hermes/
- Hermes profiles include: ai, cc, default, develop, ollama, personal, ranch, shop, systems
- No mail-related environment variables are set

## Concepts
- mail client configuration
- environment auditing
- hermes profiles

## Files
- `/opt/homebrew/bin/himalaya`
- `/Users/davec/.config/himalaya/config.toml`
- `/Users/davec/.hermes/email-triage-state.json`
- `/Users/davec/.hermes/profiles/`

_Importance: 3 · Confidence: 1_
