---
type: CommandRun
title: Verified agentmemory_observer enabled in all 7 Hermes profiles
description: Authoritative YAML parse of plugins.enabled per profile; corrected an earlier grep false negative
resource: agentmemory://observation/obs_muus0n8f_16864d6dd784
tags: ["Hermes profiles configuration", "plugins.enabled YAML parsing", "agentmemory_observer plugin", "grep context window false negative", "profile-level plugin enablement", "commandrun"]
timestamp: 2026-10-05T04:55:24.828726+00:00
source: agentmemory
session_id: 20261004_233515_2ac5e9
importance: 4
confidence: 1
---
# Summary

A python-based YAML section parser was used to authoritatively confirm that the agentmemory_observer plugin appears under plugins.enabled in every one of the seven Hermes profiles, including designer (9 enabled entries) and systems (65). The run also diagnosed a prior verification mistake: a shallow grep -A3 missed designer because its plugins block orders disabled: before enabled: around line 779, with the plugin entry at line 780. This matters because plugin enablement per profile is the correct check for memory-observer availability, and the ordering-sensitive grep heuristic should not be trusted.

## Facts
- Command ran in ~/.hermes using an inline python3 heredoc to parse ~/.hermes/profiles/{profile}/config.yaml
- Parsing extracted the plugins: block, then the enabled: list items, per profile
- agentmemory_observer is under plugins.enabled in all checked profiles: designer, worker, default, cc, ai, ollama, systems
- enabled_count per profile: designer=9, worker=1, default=1, cc=3, ai=1, ollama=5, systems=65
- A secondary grep -n -A2 "^  enabled:" on profiles/designer/config.yaml matched agentmemory_observer at relative line 22 (file line 780)
- Earlier grep using -A3 was a false negative for designer because that profile's plugins block lists disabled: first, putting enabled: at line 779
- No profiles were missing a config file; exit_code 0

## Concepts
- Hermes profiles configuration
- plugins.enabled YAML parsing
- agentmemory_observer plugin
- grep context window false negative
- profile-level plugin enablement

## Files
- `~/.hermes/profiles/designer/config.yaml`
- `~/.hermes/profiles/worker/config.yaml`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/cc/config.yaml`
- `~/.hermes/profiles/ai/config.yaml`
- `~/.hermes/profiles/ollama/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`

_Importance: 4 · Confidence: 1_
