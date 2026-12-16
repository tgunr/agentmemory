---
type: CommandRun
title: Investigate profiles/ directory status in git
description: Checking if profile files are tracked or ignored by git
resource: agentmemory://observation/obs_mt4mzrbe_6f567bff4e5a
tags: ["git ignore", ".gitignore", "file tracking", "commandrun"]
timestamp: 2026-08-22T17:13:02.471229+00:00
source: agentmemory
session_id: 20260822_120739_79f0ac
importance: 5
confidence: 1
---
# Summary

The command checked the git status of the profiles/ directory. It revealed that all profile configuration files are currently ignored by git due to rules in the .gitignore file, explaining why no files were found in the repository.

## Facts
- There are 0 tracked files under the profiles/ directory.
- profiles/develop/config.yaml and profiles/config.yaml are being ignored via .gitignore:2
- The .gitignore file has an entry '/* profiles/...' preventing tracking of these files

## Concepts
- git ignore
- .gitignore
- file tracking

## Files
- `~/.hermes/.gitignore`
- `~/.hermes/profiles/develop/config.yaml`
- `~/.hermes/profiles/config.yaml`

_Importance: 5 · Confidence: 1_
