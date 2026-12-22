---
type: CommandRun
title: GitHub API llama.cpp nightly release returns Not Found
description: SSH to pve.local querying api.github.com
resource: agentmemory://observation/obs_mtg4mwcn_e61a53056984
tags: ["GitHub REST API", "llama.cpp nightly release", "SSH remote command execution", "curl JSON parsing", "commandrun"]
timestamp: 2026-08-30T18:12:23.492571+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 3
confidence: 1
---
# Summary

An SSH command to pve.local called the GitHub REST API to list assets for the llama.cpp nightly release tag. The API returned a "Not Found" error with an empty assets array, indicating the nightly tag/release is unavailable or does not exist. The underlying shell command completed successfully with exit code 0.

## Facts
- Executed via SSH on host pve.local
- Requested https://api.github.com/repos/ggml-org/llama.cpp/releases/tags/nightly
- API response: assets: [], err: Not Found
- Shell exit code: 0, no command error

## Concepts
- GitHub REST API
- llama.cpp nightly release
- SSH remote command execution
- curl JSON parsing

_Importance: 3 · Confidence: 1_
