---
type: Search
title: Search for abacus config across shell/env/keychain - not found
description: No abacus references in common configuration locations
resource: agentmemory://observation/obs_mthgxk34_38b61999fdf7
tags: ["shell configuration search", "macOS keychain lookup", "environment variable lookup", "abacus", "search"]
timestamp: 2026-08-31T16:44:22.379316+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 3
confidence: 1
---
# Summary

The agent searched shell configuration files, environment files, environment variables, and the macOS keychain for any reference to "abacus". No matches were found in any location, indicating abacus configuration or credentials are not stored in these common places.

## Facts
- Searched ~/.zshrc, ~/.bashrc, ~/.bash_profile, ~/.zshenv, ~/.profile for "abacus" — no matches
- Searched ~/.hermes/.env, ~/.hermes/config.yaml, ~/.config/kilo/.env — no matches
- env | grep -i abacus returned no results
- security find-generic-password -s "abacus" failed: item could not be found in keychain
- Command exit code: 0

## Concepts
- shell configuration search
- macOS keychain lookup
- environment variable lookup
- abacus

## Files
- `~/.zshrc`
- `~/.bashrc`
- `~/.bash_profile`
- `~/.zshenv`
- `~/.profile`
- `~/.hermes/.env`
- `~/.hermes/config.yaml`
- `~/.config/kilo/.env`

_Importance: 3 · Confidence: 1_
