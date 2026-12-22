---
type: CommandRun
title: Discovered AGENTMEMORY_URL configuration across user config files
description: Terminal grep and sed inspection of kilo.jsonc and Hermes profiles
resource: agentmemory://observation/obs_mxubw2ul_4443c0ea8a0a
tags: ["agentmemory configuration", "AGENTMEMORY_URL environment variable", "Hermes profiles config.yaml", "kilo.jsonc", "commandrun"]
timestamp: 2026-12-19T11:23:04.941517+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

A terminal command searched shell and app config files for AGENTMEMORY_URL references and inspected kilo.jsonc lines 380-400. The output reveals the agentmemory service is configured locally across multiple Hermes profiles pointing to http://10.1.2.1:3111, while kilo.jsonc points to http://localhost:3111 with force_proxy enabled. This establishes where agentmemory endpoint configuration lives for the user environment.

## Facts
- AGENTMEMORY_URL set to http://localhost:3111 in ~/.config/kilo/kilo.jsonc line 393
- AGENTMEMORY_URL set to http://10.1.2.1:3111 in Hermes profiles: ctc (line 454), default (line 123), free (line 461), systems (line 728)
- kilo.jsonc agentmemory section uses local type with command /Volumes/AI/agentmemory-hooks/agentmemory-wrapper.sh
- kilo.jsonc agentmemory environment includes AGENTMEMORY_URL=http://localhost:3111, AGENTMEMORY_FORCE_PROXY=1, and a partially redacted AGENTMEMORY_SECRET
- agentmemory service is enabled in kilo.jsonc; another service (stgen) is disabled on port 52789

## Concepts
- agentmemory configuration
- AGENTMEMORY_URL environment variable
- Hermes profiles config.yaml
- kilo.jsonc

## Files
- `~/.config/kilo/kilo.jsonc`
- `~/.hermes/profiles/ctc/config.yaml`
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/profiles/free/config.yaml`
- `~/.hermes/profiles/systems/config.yaml`

_Importance: 5 · Confidence: 1_
