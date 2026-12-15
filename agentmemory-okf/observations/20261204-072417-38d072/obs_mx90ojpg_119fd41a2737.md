---
type: Error
title: Terminal command failed: script file not found
description: Remote execution via SSH failed due to missing local script
resource: agentmemory://observation/obs_mx90ojpg_119fd41a2737
tags: ["SSH remote execution", "bash redirection", "file not found error", "error"]
timestamp: 2026-12-04T13:26:08.068568+00:00
source: agentmemory
session_id: 20261204_072417_38d072
importance: 4
confidence: 1
---
# Summary

An attempt to run a remote bash script via SSH failed because the local script file specified in the redirection does not exist on the host machine. This prevents the execution of the 'check-carlton.sh' logic on the remote server.

## Facts
- Command attempted: ssh root@10.1.2.1 'bash -s' < /Users/davec/.hermes/cache/scratch/check-carlton.sh
- Error: /Users/davec/.hermes/cache/scratch/check-carlton.sh: No such file or directory
- The error occurred during the shell redirection phase of the SSH command

## Concepts
- SSH remote execution
- bash redirection
- file not found error

## Files
- `/Users/davec/.hermes/cache/scratch/check-carlton.sh`

_Importance: 4 · Confidence: 1_
