---
type: Search
title: Search for urgent config and hermes classify references
description: Searched ~/.hermes/config.yaml, ~/.config/kilo/command/, /opt/homebrew/bin for "urgen" and inspected hermes help
resource: agentmemory://observation/obs_mxvvwc5j_463b989fcebf
tags: ["configuration file search", "CLI command discovery", "hermes agent", "search"]
timestamp: 2026-12-20T13:30:55.489805+00:00
source: agentmemory
session_id: local-4fc0a22c307bd4ef14c6b4d0d8fe263b183b310fb4b05956a1b341bd7cac57e5
importance: 3
confidence: 1
---
# Summary

A terminal search looked for "urgent"-related configuration across Hermes config, Kilo commands, and Homebrew binaries, then listed Kilo commands and grepped hermes help for classify/urgent. Only classify.md was found as a command, with no urgent or classify references in hermes help, suggesting the feature may not be implemented or named differently.

## Facts
- No matches for "urgen" found in ~/.hermes/config.yaml, ~/.config/kilo/command/, or /opt/homebrew/bin
- ~/.config/kilo/command/ contains a single file: classify.md
- hermes binary located at /Users/davec/.hermes/hermes-agent/.hermes/bin/hermes
- hermes --help output contains no matches for "classif" or "urgen"

## Concepts
- configuration file search
- CLI command discovery
- hermes agent

## Files
- `~/.hermes/config.yaml`
- `~/.config/kilo/command/classify.md`
- `/Users/davec/.hermes/hermes-agent/.hermes/bin/hermes`

_Importance: 3 · Confidence: 1_
