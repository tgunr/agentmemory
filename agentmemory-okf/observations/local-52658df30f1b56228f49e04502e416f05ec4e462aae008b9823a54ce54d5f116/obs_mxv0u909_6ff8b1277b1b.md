---
type: CommandRun
title: Checked for Hermes Google credentials and gws/khal config
description: Terminal command run to verify presence of Google auth files and calendar sync tool configs
resource: agentmemory://observation/obs_mxv0u909_6ff8b1277b1b
tags: ["Google API credentials", "Hermes configuration", "gws khal vdirsyncer calendar sync", "commandrun"]
timestamp: 2026-12-19T23:01:30.009812+00:00
source: agentmemory
session_id: local-52658df30f1b56228f49e04502e416f05ec4e462aae008b9823a54ce54d5f116
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to check for Hermes Google API credential files and gws/khal/vdirsyncer configurations. All three Google credential JSON files and both config directories are missing, indicating no Google Calendar integration is currently configured for Hermes on this system.

## Facts
- ~/.hermes/google_token.json does not exist
- ~/.hermes/google_client_secret.json does not exist
- ~/.hermes/google_service_account.json does not exist
- ~/.config/gws directory does not exist
- ~/.config/khal directory does not exist
- Command exit code was 0 despite missing files
- Task ID: cron:579965e2d62f:51da55c9d1694490876af2e6a2e84bbb
- Tool call ID: call_05b1762aad41

## Concepts
- Google API credentials
- Hermes configuration
- gws khal vdirsyncer calendar sync

## Files
- `~/.hermes/google_token.json`
- `~/.hermes/google_client_secret.json`
- `~/.hermes/google_service_account.json`
- `~/.config/gws`
- `~/.config/khal`

_Importance: 4 · Confidence: 1_
