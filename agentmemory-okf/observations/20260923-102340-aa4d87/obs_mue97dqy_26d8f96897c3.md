---
type: discovery
title: Apple CLAUDE.md Leak Investigation
description: Researching the implications of leaked Claude Code configuration files
resource: agentmemory://observation/obs_mue97dqy_26d8f96897c3
tags: ["CLAUDE.md", "Claude Code", "build artifact leakage", "system architecture documentation", "three-role architecture", "discovery"]
timestamp: 2026-09-23T15:24:27.606747+00:00
source: agentmemory
session_id: 20260923_102340_aa4d87
importance: 5
confidence: 1
---
# Summary

A web search revealed details about a significant security/privacy leak where Apple inadvertently shipped CLAUDE.md files in the Support app. These files provided deep architectural insights into internal libraries and chat module designs, highlighting the risk of shipping AI-assistant instruction files.

## Facts
- Apple Support app v5.13 leaked CLAUDE.md files in its production bundle.
- The leaked files contained architectural context for 'SAComponents' (internal UI library) and a chat module architecture.
- The chat module architecture uses three participant roles: client, agent, and assistant.
- The leak confirms Apple engineers use Anthropic's Claude Code for production development.
- The leak was addressed in version 5.13.1.

## Concepts
- CLAUDE.md
- Claude Code
- build artifact leakage
- system architecture documentation
- three-role architecture

## Files
- `CLAUDE.md`

_Importance: 5 · Confidence: 1_
