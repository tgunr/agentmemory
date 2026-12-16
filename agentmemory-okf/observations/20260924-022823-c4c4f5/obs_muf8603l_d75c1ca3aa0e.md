---
type: file_write
title: Create certbot retry script
description: Automating non-interactive certbot dry-run via script command
resource: agentmemory://observation/obs_muf8603l_d75c1ca3aa0e
tags: ["certbot", "SSL/TLS certificate renewal", "TTY simulation", "bash scripting", "file_write"]
timestamp: 2026-09-24T07:43:09.824150+00:00
source: agentmemory
session_id: 20260924_022823_c4c4f5
importance: 5
confidence: 1
---
# Summary

A shell script was created at /tmp/fix-certbot3.sh to resolve issues with non-interactive certbot dry-runs. It uses a TTY simulation to ensure the renewal process completes correctly without being skipped due to lack of interactive session.

## Facts
- Script kills existing certbot renew processes before attempting renewal
- Uses 'script -qec' to simulate a TTY session to bypass non-interactive sleep issues
- Target certificate name is hermes.polymicro.net
- Output is piped to tail -8 to capture the end of the logs

## Concepts
- certbot
- SSL/TLS certificate renewal
- TTY simulation
- bash scripting

## Files
- `/tmp/fix-certbot3.sh`

_Importance: 5 · Confidence: 1_
