---
type: CommandRun
title: Hermes OKF mirror script executed via cron
description: Terminal command exported Hermes sessions and created archive
resource: agentmemory://observation/obs_mxx1o3zd_62feec796343
tags: ["cron job", "Hermes session export", "backup mirror script", "terminal command execution", "commandrun"]
timestamp: 2026-12-21T09:00:15.529839+00:00
source: agentmemory
session_id: local-dc37014204b9edc283c46e3c60dbd43117963f931dfeb07b315a6df4a4b76676
importance: 4
confidence: 1
---
# Summary

A cron-triggered terminal command ran the Hermes OKF mirror script, successfully exporting 1534 sessions totaling 120M to a bundle directory and creating a compressed archive. The operation completed with exit code 0 in approximately 5.5 seconds with no errors.

## Facts
- Command: /Users/davec/.hermes/scripts/hermes-okf-mirror.sh
- Exported 1534 sessions, size 120M, to /Users/davec/data/hermes-okf/bundle
- Archive created: /Users/davec/data/hermes-okf/hermes-okf-20261221.tar.gz
- Exit code: 0, duration: 5469ms, status: ok
- Task ID: cron:4b310d35c4fd:00f6ae5ed27f44afbf6d720c2df5123e

## Concepts
- cron job
- Hermes session export
- backup mirror script
- terminal command execution

## Files
- `/Users/davec/.hermes/scripts/hermes-okf-mirror.sh`
- `/Users/davec/data/hermes-okf/bundle`
- `/Users/davec/data/hermes-okf/hermes-okf-20261221.tar.gz`

_Importance: 4 · Confidence: 1_
