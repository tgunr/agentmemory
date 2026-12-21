---
type: CommandRun
title: Copy amazon-access skill to mini.local via tar-over-SSH
description: Transferred amazon-access directory and verified remote contents
resource: agentmemory://observation/obs_mxuuq80q_c181e7c36199
tags: ["tar over ssh", "remote file transfer", "skill deployment", "amazon-access skill", "commandrun"]
timestamp: 2026-12-19T20:10:24.410686+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 4
confidence: 1
---
# Summary

The amazon-access skill source tree was archived with tar and streamed over SSH to mini.local, then extracted into ~/.hermes/amazon-access-src. The follow-up ls confirmed all expected top-level files and directories arrived intact (config.example.toml, DESIGN.md, pyproject.toml, README.md, scripts, SKILL.md, src, tests), indicating the skill was successfully staged on the remote machine.

## Facts
- Source directory: /home/davec/.hermes/skills/integrations/amazon-access/scripts, archiving subdirectory amazon-access
- Remote host: mini.local, extraction target: ~/.hermes/amazon-access-src
- Remote listing of ~/.hermes/amazon-access-src/amazon-access returned: config.example.toml, DESIGN.md, pyproject.toml, README.md, scripts, SKILL.md, src, tests
- Exit code 0, no error, duration 836 ms (timeout 120 s)

## Concepts
- tar over ssh
- remote file transfer
- skill deployment
- amazon-access skill

## Files
- `/home/davec/.hermes/skills/integrations/amazon-access/scripts/amazon-access`
- `~/.hermes/amazon-access-src/amazon-access`

_Importance: 4 · Confidence: 1_
