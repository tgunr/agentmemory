---
type: CommandRun
title: Hermes OKF mirror backup completed successfully
description: Terminal command exported 1469 sessions to /home/davec/data/okf/hermes/bundle
resource: agentmemory://observation/obs_mxu6oexw_aeca21590e6b
tags: ["Hermes session backup", "data mirroring", "tar.gz archive", "directory ownership chown", "commandrun"]
timestamp: 2026-12-19T08:57:09.284796+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 5
confidence: 1
---
# Summary

A terminal command changed ownership of /home/davec/data/okf to davec:davec, then ran the Hermes OKF mirror script which exported 1469 sessions totaling 33M into the bundle directory, created a tar.gz archive, and left the full hermes directory at 62M. The command completed successfully with exit code 0 in about 15 seconds.

## Facts
- Terminal tool call_40ded60de730e565f3e9e1ff executed with exit code 0 and no error
- Command changed ownership of /home/davec/data/okf to davec:davec
- hermes-okf-mirror.sh exported 1469 Hermes sessions totaling 33M
- Archive created at /home/davec/data/okf/hermes/hermes-okf-20261219.tar.gz
- Bundle directory contains 1469 items; total hermes directory size is 62M
- Duration was 15367 ms (~15 seconds)

## Concepts
- Hermes session backup
- data mirroring
- tar.gz archive
- directory ownership chown

## Files
- `/home/davec/data/okf`
- `/home/davec/data/okf/hermes`
- `/home/davec/data/okf/hermes/bundle`
- `/home/davec/data/okf/hermes/hermes-okf-20261219.tar.gz`
- `/home/davec/.hermes/scripts/hermes-okf-mirror.sh`

_Importance: 5 · Confidence: 1_
