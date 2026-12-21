---
type: CommandRun
title: himalaya email client version and envelope list
description: Terminal command executed successfully
resource: agentmemory://observation/obs_mxwf5tqf_c8f9de5d3c83
tags: ["himalaya email client", "IMAP/JMAP envelope listing", "macOS terminal command", "commandrun"]
timestamp: 2026-12-20T22:30:10.887685+00:00
source: agentmemory
session_id: local-f92e48b592dac3eaa02379ec969d357e641f770e19293a5a1a4c3117c7f88d56
importance: 3
confidence: 1
---
# Summary

A terminal command was run to check the himalaya email client version and list the first 3 envelopes from the default account. The command succeeded, confirming himalaya v2.1.0 with IMAP, JMAP, Gmail, and other features on macOS aarch64. The inbox contains cron notifications from syncoid-runner and a message from PwnCNC about brush material.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build: macos aarch64, features: +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir
- Listed 3 envelopes from default account; most recent from PwnCNC about "Brush Material"
- Two cron emails from syncoid-runner for datasets beta/3cl and alpha/www
- Command exit code 0, status ok, duration 1944ms

## Concepts
- himalaya email client
- IMAP/JMAP envelope listing
- macOS terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
