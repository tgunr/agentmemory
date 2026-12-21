---
type: CommandRun
title: Hermes directory inventory and bundle size check
description: Terminal listing and du of /home/davec/data/okf/hermes/
resource: agentmemory://observation/obs_mxvma6iy_96e1db695aa6
tags: ["terminal command", "directory listing", "disk usage", "tar.gz archive backup", "commandrun"]
timestamp: 2026-12-20T09:01:45.226276+00:00
source: agentmemory
session_id: local-b6b4c9c4a5124a053bbe7f6e6300f00138904a6db178f7ab7b153c366c5abf6d
importance: 2
confidence: 1
---
# Summary

A terminal check inventoried the hermes data directory and measured its bundle contents. It found two daily tar.gz archives plus a log and a 54M bundle, with a successful exit status.

## Facts
- Command ran successfully with exit code 0 and no error message.
- /home/davec/data/okf/hermes/ contains a bundle directory, hermes-okf-20261219.tar.gz, hermes-okf-20261220.tar.gz, and mirror.log.
- hermes-okf-20261219.tar.gz is 29,868,317 bytes dated Dec 19 02:57.
- hermes-okf-20261220.tar.gz is 30,858,636 bytes dated Dec 20 03:01.
- mirror.log is 132 bytes dated Dec 20 03:01.
- The bundle directory is dated Dec 20 03:01 and totals 54M.

## Concepts
- terminal command
- directory listing
- disk usage
- tar.gz archive backup

## Files
- `/home/davec/data/okf/hermes/`
- `/home/davec/data/okf/hermes/bundle`
- `/home/davec/data/okf/hermes/hermes-okf-20261219.tar.gz`
- `/home/davec/data/okf/hermes/hermes-okf-20261220.tar.gz`
- `/home/davec/data/okf/hermes/mirror.log`

_Importance: 2 · Confidence: 1_
