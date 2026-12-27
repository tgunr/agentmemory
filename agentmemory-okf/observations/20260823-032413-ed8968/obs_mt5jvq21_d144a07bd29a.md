---
type: file_write
title: Created /tmp/okf-probe.sh auth probe script
description: Script reads AGENTMEMORY_SECRET from ~/.agentmemory/.env and probes the local export endpoint
resource: agentmemory://observation/obs_mt5jvq21_d144a07bd29a
tags: ["bash script", "curl HTTP probe", "bearer token auth", "environment secret handling", "agentmemory export endpoint", "file_write"]
timestamp: 2026-08-23T08:33:41.543906+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 4
confidence: 1
---
# Summary

A probe script was created to test whether the local agentmemory export endpoint on 127.0.0.1:3111 is reachable and authenticated. It fetches the secret from a local env file rather than hardcoding it, which keeps credentials out of the script body. This helps verify the export/backup pipeline works before relying on it.

## Facts
- Script written to /tmp/okf-probe.sh (511 bytes) and verified; resolved path is /private/tmp/okf-probe.sh
- Lint skipped because no linter supports .sh files
- Script extracts AGENTMEMORY_SECRET from ~/.agentmemory/.env via grep '^AGENTMEMORY_SECRET=' and exits 1 with AUTH_FAILED if empty
- Makes a curl request to http://127.0.0.1:3111/agentmemory/export with Authorization: Bearer $SECRET, max-time 90
- Saves response to /tmp/okf-probe.json, prints HTTP status, time_total, byte count, and first 400 bytes

## Concepts
- bash script
- curl HTTP probe
- bearer token auth
- environment secret handling
- agentmemory export endpoint

## Files
- `/tmp/okf-probe.sh`
- `/tmp/okf-probe.json`
- `~/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
