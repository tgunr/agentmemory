---
type: CommandRun
title: Checked Amazon session credentials and access directory
description: Terminal check on macOS for Hermes Amazon session storage and related processes
resource: agentmemory://observation/obs_my1gjjnj_d59efa4a86dc
tags: ["macOS Keychain lookup", "Amazon session credentials", "Hermes Amazon access directory", "Playwright process check", "commandrun"]
timestamp: 2026-12-24T11:07:41.503785+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 2
confidence: 1
---
# Summary

The agent checked whether Amazon session credentials were stored in macOS Keychain and inspected the Hermes Amazon access directory. Both Keychain entries were absent, while the directory still contained a config file and lock file, and no relevant automation processes were active.

## Facts
- Keychain service hermes-amazon accounts session.cookies and session.meta were both missing.
- Directory ~/.hermes/amazon-access/ exists and contains config.toml (795 bytes, modified Dec 19 14:10) and an empty run.lock (0 bytes, modified Dec 19 14:33).
- No processes matching amazon-access or playwright were shown in the filtered ps output.
- The terminal command completed with exit code 0.

## Concepts
- macOS Keychain lookup
- Amazon session credentials
- Hermes Amazon access directory
- Playwright process check

## Files
- `~/.hermes/amazon-access/config.toml`
- `~/.hermes/amazon-access/run.lock`

_Importance: 2 · Confidence: 1_
