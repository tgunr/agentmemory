---
type: CommandRun
title: AM worker and port 3111 status check
description: nightly_okf_index.sh verification and REST worker runtime check
resource: agentmemory://observation/obs_mxx2bl2v_01bde674524f
tags: ["process monitoring", "port listening", "REST worker", "cron task", "commandrun"]
timestamp: 2026-12-21T09:18:30.775344+00:00
source: agentmemory
session_id: local-875f9572a8f8724aa2208d2951b4f2235b455907c40ef0e442d272cd8476dbe9
importance: 4
confidence: 1
---
# Summary

A terminal command verified that the nightly index script exists and is executable, confirmed AM worker processes are running, and confirmed port 3111 is listening via an http process. This indicates the AM REST worker is operational and the nightly OkF index infrastructure is in place.

## Facts
- nightly_okf_index.sh exists at /home/davec/.hermes/scripts/nightly_okf_index.sh, is executable (rwxr-xr-x), 1674 bytes, owned by davec
- AM REST worker processes are running: PIDs 1848848 (bash), 2060665 (sh), 2060666 (MainThread)
- Port 3111 is LISTENing via http process PID 2060549 (user davec) on TCP *:3111
- Terminal command exited with code 0 and no error

## Concepts
- process monitoring
- port listening
- REST worker
- cron task

## Files
- `/home/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 4 · Confidence: 1_
