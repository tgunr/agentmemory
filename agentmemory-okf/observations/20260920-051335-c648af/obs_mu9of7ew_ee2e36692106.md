---
type: CommandRun
title: Locate hermes binary on remote host
description: Searching via SSH for hermes installations
resource: agentmemory://observation/obs_mu9of7ew_ee2e36692106
tags: ["remote command execution", "SSH", "PATH environment variable", "hermes binary", "commandrun"]
timestamp: 2026-09-20T10:31:35.993934+00:00
source: agentmemory
session_id: 20260920_051335_c648af
importance: 4
confidence: 1
---
# Summary

The agent executed a remote search on pro.local to identify the location of the hermes executable. While the binary exists in a specific hidden directory, it is not currently in the user's PATH.

## Facts
- The hermes binary was found at /Users/davec/.hermes/hermes-agent/hermes on the remote host pro.local
- The 'which' command failed to find 'hermes' in the system PATH
- SSH connection was successful using BatchMode and a 5s timeout

## Concepts
- remote command execution
- SSH
- PATH environment variable
- hermes binary

## Files
- `/Users/davec/.hermes/hermes-agent/hermes`

_Importance: 4 · Confidence: 1_
