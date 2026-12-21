---
type: CommandRun
title: GitHub fork probe failed with auth/credential error
description: git ls-remote against tgunr/hermes-webui could not authenticate
resource: agentmemory://observation/obs_mt9y92te_3ceb6beca8fc
tags: ["git ls-remote", "GitHub authentication", "fork existence probe", "non-interactive credentials", "exit code masking via pipe", "commandrun"]
timestamp: 2026-08-26T10:27:03.933443+00:00
source: agentmemory
session_id: 20260826_042520_24540e
importance: 4
confidence: 1
---
# Summary

The agent ran a read-only git ls-remote probe to discover whether the fork tgunr/hermes-webui exists on GitHub. The command failed with a credential error ("could not read Username for 'https://github.com': Device not configured") plus "failed to get: -25308", so no refs were returned. Because the exit code was masked by the pipe, this result is inconclusive about repository existence and indicates GitHub access requires credentials or a non-interactive auth method (e.g., token, SSH, or gh CLI).

## Facts
- Command: git ls-remote --heads https://github.com/tgunr/hermes-webui, piped to head -5 with echo of $?
- Output contained two errors: "fatal: failed to get: -25308" and "fatal: could not read Username for 'https://github.com': Device not configured"
- Reported exit code was 0 (masked by the pipe to head/echo); no refs were listed
- The probe was explicitly read-only, intended to check whether fork tgunr/hermes-webui exists
- Failure reason is credential-related (no stored GitHub credentials / non-interactive terminal), not proof the repo is absent

## Concepts
- git ls-remote
- GitHub authentication
- fork existence probe
- non-interactive credentials
- exit code masking via pipe

## Files
- `https://github.com/tgunr/hermes-webui`

_Importance: 4 · Confidence: 1_
