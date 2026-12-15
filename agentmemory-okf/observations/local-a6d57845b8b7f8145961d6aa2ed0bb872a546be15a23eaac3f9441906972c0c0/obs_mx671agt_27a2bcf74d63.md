---
type: CommandRun
title: Terminal command failure
description: Attempted to search Himalaya envelope and list Calendars directory
resource: agentmemory://observation/obs_mx671agt_27a2bcf74d63
tags: ["CLI configuration", "Himalaya envelope search", "backend configuration", "commandrun"]
timestamp: 2026-12-02T14:00:41.789154+00:00
source: agentmemory
session_id: local-a6d57845b8b7f8145961d6aa2ed0bb872a546be15a23eaac3f9441906972c0c0
importance: 3
confidence: 1
---
# Summary

The user attempted to search email via the Himalaya CLI and inspect the local Calendars directory. The Himalaya command failed because the account configuration lacks a valid backend definition.

## Facts
- Command attempted: himalaya envelope search --account default --page-size 40 'date 2026-12-02'; /bin/ls -A ~/Library/Calendars
- Himalaya error: No backend matching `auto` is configured for this account
- Exit code was 0 despite the error message output

## Concepts
- CLI configuration
- Himalaya envelope search
- backend configuration

## Files
- `~/Library/Calendars`

_Importance: 3 · Confidence: 1_
