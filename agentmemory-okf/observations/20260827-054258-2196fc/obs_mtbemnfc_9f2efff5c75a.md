---
type: discovery
title: Investigated hermes CLI and configuration files
description: Post-tool-call terminal inspection of hermes CLI location and ~/.hermes config
resource: agentmemory://observation/obs_mtbemnfc_9f2efff5c75a
tags: ["CLI tool configuration", "pyenv shims", "dotenv environment files", "gitignore", "discovery"]
timestamp: 2026-08-27T10:53:17.136781+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 3
confidence: 1
---
# Summary

Ran a terminal command to locate the hermes CLI and inspect configuration files in ~/.hermes and ~/sources/hermes-knowledge. Found that hermes is a pyenv shim, and that ~/.hermes already contains both a .env file and a .gitignore file, while the sources/hermes-knowledge directory has no .gitignore. This matters for understanding where hermes configuration lives and what files may need to be managed or ignored.

## Facts
- Hermes CLI is located at /Users/davec/.pyenv/shims/hermes
- readlink -f returns the same shim path, indicating it is a pyenv shim not a direct binary
- An existing .env file exists at /Users/davec/.hermes/.env with 25745 bytes (permissions -rw-------)
- A .gitignore file exists at /Users/davec/.hermes/.gitignore with 409 bytes
- No .gitignore exists at ~/sources/hermes-knowledge/.gitignore

## Concepts
- CLI tool configuration
- pyenv shims
- dotenv environment files
- gitignore

## Files
- `/Users/davec/.pyenv/shims/hermes`
- `/Users/davec/.hermes/.env`
- `/Users/davec/.hermes/.gitignore`
- `~/sources/hermes-knowledge/.gitignore`

_Importance: 3 · Confidence: 1_
