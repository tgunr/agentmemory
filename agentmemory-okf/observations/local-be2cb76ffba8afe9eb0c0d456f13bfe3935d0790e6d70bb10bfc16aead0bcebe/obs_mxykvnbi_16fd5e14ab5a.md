---
type: CommandRun
title: List voice-translate project directory and check parent permissions
description: Ran ls -la and stat on /home/projects paths
resource: agentmemory://observation/obs_mxykvnbi_16fd5e14ab5a
tags: ["directory permissions", "file system inspection", "Linux terminal command", "commandrun"]
timestamp: 2026-12-22T10:45:46.062780+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to inspect the voice-translate project directory and verify ownership/permissions of parent directories. The listing shows the project contains AGENTS.md and a DOC directory, all owned by user davec with restrictive 700 permissions on parent directories.

## Facts
- Command: ls -la /home/projects/Develop/voice-translate | head -5; stat -c '%n %U %G %a' /home/projects /home/projects/Develop
- voice-translate contains AGENTS.md (687 bytes) and DOC directory, owned by davec:davec with drwx------ permissions
- /home/projects and /home/projects/Develop both have 700 permissions, owned by davec:davec
- Exit code 0, no error, duration 239ms

## Concepts
- directory permissions
- file system inspection
- Linux terminal command

## Files
- `/home/projects/Develop/voice-translate/AGENTS.md`
- `/home/projects/Develop/voice-translate/DOC`
- `/home/projects`
- `/home/projects/Develop`

_Importance: 3 · Confidence: 1_
