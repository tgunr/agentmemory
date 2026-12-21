---
type: discovery
title: Viewed logging-management skill documentation
description: skill_view retrieved logging-management skill from local skill directory
resource: agentmemory://observation/obs_mxfwe1ng_8120ce30dde6
tags: ["logging management", "logrotate", "log truncation", "skill system", "logging-management", "discovery"]
timestamp: 2026-12-09T09:00:22.876143+00:00
source: agentmemory
session_id: local-5fabe598064f345bb2a50d7d857221018b82d27b6f551c2c48b52fccd3e5a1b8
importance: 2
confidence: 1
---
# Summary

The agent viewed the logging-management skill documentation, which details procedures for managing, truncating, and rotating log files to save space. This matters because it provides operational guidance for controlling log file growth, including immediate truncation using shell redirection for very large files and logrotate configuration with absolute paths to avoid macOS path expansion issues.

## Facts
- Skill name: logging-management
- Skill path: logging-management/SKILL.md
- Skill directory: /Users/davec/.hermes/skills/logging-management
- Readiness status: available
- Procedure covers: identify growth, immediate truncation via > /path/to/file, configuration tuning via log_level, automation via logrotate
- Pitfalls documented: massive file timeout with truncate -s 0, macOS ~ path expansion in logrotate

## Concepts
- logging management
- logrotate
- log truncation
- skill system
- logging-management

## Files
- `logging-management/SKILL.md`
- `/Users/davec/.hermes/skills/logging-management`

_Importance: 2 · Confidence: 1_
