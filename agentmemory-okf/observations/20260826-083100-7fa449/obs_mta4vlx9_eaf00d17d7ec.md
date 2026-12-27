---
type: Search
title: Found suspend-mini.sh scripts across Hermes skills
description: Searched /Users/davec/.hermes for suspend|mini-suspend patterns
resource: agentmemory://observation/obs_mta4vlx9_eaf00d17d7ec
tags: ["macos memory optimization", "suspend-mini.sh", "guard-safe scripting", "osascript GUI automation", "search"]
timestamp: 2026-08-26T13:32:32.826742+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 5
confidence: 1
---
# Summary

Searched the Hermes configuration directory for suspend-related scripts and discovered several versions of suspend-mini.sh and resume-mini.sh across different skill directories. The scripts free RAM on a Mac mini by quitting GUI applications via osascript, with host guards to prevent accidental execution on the wrong machine. One variant also stops Ollama for maximum memory savings.

## Facts
- 43 total matches found across multiple files
- Multiple versions of suspend-mini.sh exist in macos-memory-optimization, macos-process-control skills, and /Users/davec/.hermes/scripts/
- Scripts are guard-safe: only run on mini.local, refuse other hosts with exit code 2
- Pure osascript approach (no launchctl) after prior launchctl bootout was blocked
- Support --dry-run mode to print plan without changes
- Save state to $HOME/.hermes/suspend-mini-state.txt (or .json in memory-optimization version) for resume-mini.sh
- One version has --ollama flag to also stop Ollama's server for maximum memory freeing
- Companion resume-mini.sh scripts exist to relaunch quit GUI apps

## Concepts
- macos memory optimization
- suspend-mini.sh
- guard-safe scripting
- osascript GUI automation

## Files
- `/Users/davec/.hermes/skills/macos/macos-memory-optimization/SKILL.md`
- `/Users/davec/.hermes/skills/macos/macos-memory-optimization/scripts/suspend-mini.sh`
- `/Users/davec/.hermes/skills/macos/macos-memory-optimization/scripts/resume-mini.sh`
- `/Users/davec/.hermes/skills/macos/macos-process-control/scripts/suspend-mini.sh`
- `/Users/davec/.hermes/skills/macos/macos-process-control/scripts/resume-mini.sh`
- `/Users/davec/.hermes/scripts/suspend-mini.sh`

_Importance: 5 · Confidence: 1_
