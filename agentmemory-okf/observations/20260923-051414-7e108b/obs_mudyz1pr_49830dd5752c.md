---
type: CommandRun
title: Discovered kilo configuration file locations
description: Searched common config paths for kilo settings files
resource: agentmemory://observation/obs_mudyz1pr_49830dd5752c
tags: ["configuration file discovery", "kilo config", "dotfiles", "commandrun"]
timestamp: 2026-09-23T10:38:02.605379+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 2
confidence: 1
---
# Summary

A terminal search was run to locate kilo configuration files across multiple conventional paths. The search succeeded in finding config directories at both ~/.config/kilo/ and ~/.kilo/, each containing a kilo.json file, while no matches appeared under Application Support or as top-level home files. This establishes where kilo settings are stored on the system.

## Facts
- Command checked ~/.config/kilo/, ~/.kilo/, ~/Library/Application Support/, ~/kilo.json, and ~/.kilo.json
- ~/.config/kilo/ exists and contains kilo.json (419 bytes) and kilo.jsonc (25961 bytes)
- ~/.kilo/ exists and contains kilo.json (433 bytes)
- No kilo matches found in ~/Library/Application Support/ or as standalone home-directory kilo.json files
- Exit code was 0 with no errors

## Concepts
- configuration file discovery
- kilo config
- dotfiles

## Files
- `~/.config/kilo/kilo.json`
- `~/.config/kilo/kilo.jsonc`
- `~/.kilo/kilo.json`

_Importance: 2 · Confidence: 1_
