---
type: CommandRun
title: Checked git status of ~/.hermes and ~/sources/hermes-knowledge repos
description: Post-tool-call terminal inspection of two repository paths
resource: agentmemory://observation/obs_mtbemkf1_300c3a022566
tags: ["git repository", "git status", "tracked files", "commandrun"]
timestamp: 2026-08-27T10:53:13.138221+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 4
confidence: 1
---
# Summary

Ran a terminal command to verify whether ~/.hermes and ~/sources/hermes-knowledge are git repositories and to check their status. ~/.hermes is a valid git repo with many tracked files modified, while ~/sources/hermes-knowledge is not a git repo despite the path existing. This confirms ~/.hermes as the active Hermes knowledge repository with uncommitted changes across config, skills, and memories.

## Facts
- ~/.hermes is a git repository at /Users/davec/.hermes
- config.yaml is tracked in ~/.hermes
- ~/.hermes has 22 modified files including config.yaml, hermes-agent, memories/MEMORY.md, memories/USER.md, skills/.curator_ledger.jsonl, skills/.hub/audit.log, skills/.hub/lock.json, and multiple skills/ directories
- ~/sources/hermes-knowledge path resolves to /Volumes/alpha/sources but is not a valid git repository (git status failed with exit code 255)

## Concepts
- git repository
- git status
- tracked files

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/hermes-agent`
- `~/.hermes/memories/MEMORY.md`
- `~/.hermes/memories/USER.md`
- `~/.hermes/skills/.curator_ledger.jsonl`
- `~/.hermes/skills/.hub/audit.log`
- `~/.hermes/skills/.hub/lock.json`

_Importance: 4 · Confidence: 1_
