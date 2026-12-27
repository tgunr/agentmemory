---
type: FileRead
title: Read Hermes config.yaml command definitions
description: Lines 910-954 of /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_muqj3l1g_83d5788ebd08
tags: ["Hermes configuration", "YAML command definitions", "exec type commands", "fileread"]
timestamp: 2026-10-02T05:34:40.705674+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 2
confidence: 1
---
# Summary

Read a section of the Hermes YAML configuration file defining executable commands. The section maps command names to shell or Python script invocations, mostly under the hermes-knowledge repository. The file is larger than the read window, so additional command definitions remain beyond line 954.

## Facts
- Read lines 910-954 from /Users/davec/.hermes/config.yaml via read_file tool
- File contains Hermes skill/command definitions with type: exec entries including mini-restore, mini-suspend, model-switch, optimize, project-detect, project-list, project-stats, research, reset, route, session-merge, session-move, session-transfer, skill-to-external, and sync-external
- Commands reference scripts under ~/sources/hermes-knowledge/skills/ and ~/sources/hermes-knowledge/scripts/
- File has 1191 total lines and 29074 bytes; output truncated at line 954, hint suggests offset=955 to continue

## Concepts
- Hermes configuration
- YAML command definitions
- exec type commands

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
