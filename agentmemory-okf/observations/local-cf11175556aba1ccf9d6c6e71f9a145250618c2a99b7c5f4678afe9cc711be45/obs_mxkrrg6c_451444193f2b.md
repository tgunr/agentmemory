---
type: CommandRun
title: Inspect Hermes installation and environment
description: Checking directories, version, and installation details
resource: agentmemory://observation/obs_mxkrrg6c_451444193f2b
tags: ["environment inspection", "version checking", "Hermes Agent", "commandrun"]
timestamp: 2026-12-12T18:49:41.028035+00:00
source: agentmemory
session_id: local-cf11175556aba1ccf9d6c6e71f9a145250618c2a99b7c5f4678afe9cc711be45
importance: 3
confidence: 1
---
# Summary

The user executed a series of commands to locate Hermes-related application support files, caches, and release binaries. The output confirms the current agent version, installation path, and environment details like Python and OpenAI SDK versions.

## Facts
- Hermes Agent version is v1.0.2+487.gd284e59 (2026.9.24)
- Install directory: /Users/davec/.hermes/hermes-agent
- Install method: git
- Python version: 3.14.9
- OpenAI SDK version: 2.54.0
- An update is available via 'hermes update'

## Concepts
- environment inspection
- version checking
- Hermes Agent

## Files
- `~/.hermes/hermes-agent/apps/desktop/release`
- `~/Library/Application Support/hermes*`
- `~/Library/Caches/hermes*`

_Importance: 3 · Confidence: 1_
