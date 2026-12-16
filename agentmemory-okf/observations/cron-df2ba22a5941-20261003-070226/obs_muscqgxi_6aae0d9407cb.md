---
type: file_edit
title: Update kilo-agentmemory-integration documentation
description: Adding critical troubleshooting steps for agentmemory launchd and nightly scripts
resource: agentmemory://observation/obs_muscqgxi_6aae0d9407cb
tags: ["launchd bootstrapping", "cron job limitations", "idempotent indexing", "process verification", "error handling", "file_edit"]
timestamp: 2026-10-03T12:12:03.509201+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20261003_070226
importance: 5
confidence: 1
---
# Summary

The documentation for kilo-agentmemory-integration was patched to include crucial troubleshooting information regarding launchd bootstrapping failures in cron environments and unreliable exit codes in the nightly indexing script. This prevents misdiagnosis of connection errors and ensures correct recovery procedures are followed.

## Facts
- Connection refused (Errno 61) + failed: 33 can indicate agentmemory is not loaded in launchd, distinct from relocation breakage.
- If `launchctl list | grep agentmemory` is empty, the LaunchAgent was never bootstrapped.
- `launchctl bootstrap gui/$(id -u) <plist>` fails in unattended cron sessions with error 125.
- Recovery from cron requires starting the wrapper as a Hermes-tracked background process via `terminal` command.
- Verification commands: `pgrep -fl 'dist/index.mjs'` and `lsof -nP -iTCP:3111 -sTCP:LISTEN`.
- The nightly script exit code is unreliable; must parse `indexed/skipped/failed` from `nightly.log`.
- `nightly_okf_index.sh` is idempotent due to content-hash deduplication.

## Concepts
- launchd bootstrapping
- cron job limitations
- idempotent indexing
- process verification
- error handling

_Importance: 5 · Confidence: 1_
