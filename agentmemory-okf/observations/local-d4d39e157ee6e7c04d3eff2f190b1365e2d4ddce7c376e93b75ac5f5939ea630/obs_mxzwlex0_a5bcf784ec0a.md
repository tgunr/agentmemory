---
type: CommandRun
title: Hermes OKF mirror backup completed successfully
description: Cron task exported 1504 Hermes sessions (50M) and archived tarball
resource: agentmemory://observation/obs_mxzwlex0_a5bcf784ec0a
tags: ["backup", "mirror", "Hermes sessions", "OKF", "cron job", "commandrun"]
timestamp: 2026-12-23T09:01:30.180041+00:00
source: agentmemory
session_id: local-d4d39e157ee6e7c04d3eff2f190b1365e2d4ddce7c376e93b75ac5f5939ea630
importance: 5
confidence: 1
---
# Summary

A scheduled cron task ran the Hermes OKF mirror script, exporting 1504 sessions totaling 50MB to /home/davec/data/okf/hermes/bundle and creating a dated tarball archive. The operation completed successfully with no errors.

## Facts
- Command: bash /home/davec/.hermes/scripts/hermes-okf-mirror.sh
- Status: ok, exit_code: 0, duration: 37256ms
- Sessions exported: 1504, bundle size: 50M
- Archive created: /home/davec/data/okf/hermes/hermes-okf-20261223.tar.gz
- Task ID: cron:4b310d35c4fd:e76cea2c42eb45488708967d8d80d540

## Concepts
- backup
- mirror
- Hermes sessions
- OKF
- cron job

## Files
- `/home/davec/.hermes/scripts/hermes-okf-mirror.sh`
- `/home/davec/data/okf/hermes/bundle`
- `/home/davec/data/okf/hermes/hermes-okf-20261223.tar.gz`

_Importance: 5 · Confidence: 1_
