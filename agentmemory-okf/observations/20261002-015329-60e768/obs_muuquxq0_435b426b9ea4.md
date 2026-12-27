---
type: CommandRun
title: Inspect Hermes backups, profiles, git status
description: Checked backup files and repository state
resource: agentmemory://observation/obs_muuquxq0_435b426b9ea4
tags: ["git status", "Hermes profiles", "backup inspection", "commandrun"]
timestamp: 2026-10-05T04:22:58.869883+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 4
confidence: 1
---
# Summary

Inspected the Hermes backup directory, profile list, shared command file locations, and repository status. The local repository is ahead of origin and has modified config.yaml.

## Facts
- Backups directory contains config/, config-interpreter-manifest-20261003-102414.json, a config.yaml backup file, and develop-delete-20261001_141619/
- /Users/davec/sources/hermes-knowledge/config/shared-commands.txt exists; /Users/davec/.hermes/config/shared-commands.txt was not listed
- Profiles: ai, cc, default, designer, ollama, systems, worker
- /Users/davec/.hermes is a git work tree on master, 7 commits ahead of origin/master
- config.yaml has unstaged modifications

## Concepts
- git status
- Hermes profiles
- backup inspection

## Files
- `/Users/davec/sources/hermes-knowledge/config/shared-commands.txt`
- `/Users/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
