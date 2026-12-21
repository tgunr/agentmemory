---
type: CommandRun
title: Environment check: himalaya CLI, gcloud auth, Hermes skills dir
description: Verified email/cloud tooling availability for Gmail or Google Workspace access
resource: agentmemory://observation/obs_mtbfypr2_55a6c7164d4e
tags: ["himalaya CLI email client", "IMAP/SMTP configuration", "gcloud authentication", "Google Workspace skill", "environment discovery", "Hermes skills directory", "commandrun"]
timestamp: 2026-08-27T11:30:39.694800+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260827_063018
importance: 4
confidence: 1
---
# Summary

An environment discovery command confirmed that the machine has both himalaya (IMAP/SMTP CLI, v1.1.0) with a config file and gcloud with existing credentials for Google account access. It also revealed a populated Hermes skills directory with curator/usage metadata. The skills listing was truncated by head, so whether a google-workspace skill exists still needs verification.

## Facts
- himalaya binary present at /opt/homebrew/bin/himalaya
- himalaya version v1.1.0, features: +smtp +wizard +pgp-commands +imap +maildir +sendmail; build macos aarch64
- Config exists at ~/.config/himalaya/config.toml (598 bytes, mode 600) so himalaya is configured
- ~/.hermes/skills/ exists with 69 entries; dot-entries include .archive, .bundled_manifest, .curator_backups, .curator_ledger.jsonl (89403 bytes), .curator_state, .hub, .usage.json
- The `ls | head` output was consumed by dotfiles, so no actual skill directory names (e.g. google-workspace) were confirmed
- gcloud present at /opt/homebrew/bin/gcloud
- ~/.config/gcloud contains access_tokens.db, credentials.db, active_config, configurations, legacy_credentials, default_configs.db, gce, logs, virtenv — indicating existing authenticated gcloud config
- Command exited with code 0 and no error

## Concepts
- himalaya CLI email client
- IMAP/SMTP configuration
- gcloud authentication
- Google Workspace skill
- environment discovery
- Hermes skills directory

## Files
- `/opt/homebrew/bin/himalaya`
- `/opt/homebrew/bin/gcloud`
- `~/.config/himalaya/config.toml`
- `~/.hermes/skills/`
- `~/.hermes/skills/.bundled_manifest`
- `~/.hermes/skills/.curator_ledger.jsonl`
- `~/.hermes/skills/.usage.json`
- `~/.config/gcloud`

_Importance: 4 · Confidence: 1_
