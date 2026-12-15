---
type: CommandRun
title: Check GitHub environment variables
description: Inspecting shell environment for GitHub/GH related configuration
resource: agentmemory://observation/obs_mtpqegl0_4be6f6b0b46f
tags: ["environment variables", "GitHub CLI configuration", "shell environment", "commandrun"]
timestamp: 2026-09-06T11:31:36.942179+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_063037
importance: 2
confidence: 0.9
---
# Summary

The agent attempted to identify existing GitHub authentication or configuration credentials in the environment variables. The empty output indicates that no such variables are currently set in the active shell session.

## Facts
- Command executed: env | rg '^(GITHUB|GH)_'
- No GitHub or GH prefixed environment variables were found in the current environment

## Concepts
- environment variables
- GitHub CLI configuration
- shell environment

_Importance: 2 · Confidence: 0.9_
