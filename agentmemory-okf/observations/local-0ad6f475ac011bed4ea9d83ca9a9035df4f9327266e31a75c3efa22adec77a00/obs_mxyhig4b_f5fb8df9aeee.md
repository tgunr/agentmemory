---
type: CommandRun
title: Hermes project list via terminal command
description: develop profile missing; default profile lists demo project
resource: agentmemory://observation/obs_mxyhig4b_f5fb8df9aeee
tags: ["CLI profile management", "hermes CLI", "project listing", "commandrun"]
timestamp: 2026-12-22T09:11:31.355014+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 3
confidence: 1
---
# Summary

The terminal ran a hermes CLI command to list projects under two profiles. The 'develop' profile does not exist, returning an error with a creation hint, while the 'default' profile successfully lists one project named 'demo' containing two folders. This confirms the current hermes profile configuration and available projects.

## Facts
- tool_name: terminal, tool_call_id: call_be12d9fe56fdc3ee67d6470e
- Command: hermes -p develop project list 2&>1 | head -5; echo ---; hermes -p default project list 2&>1 | head -5
- Profile 'develop' does not exist; CLI suggests: hermes profile create develop
- Profile 'default' lists project 'demo' (Demo) with 2 folders
- Exit code 0, duration 6390 ms, status ok

## Concepts
- CLI profile management
- hermes CLI
- project listing

_Importance: 3 · Confidence: 1_
