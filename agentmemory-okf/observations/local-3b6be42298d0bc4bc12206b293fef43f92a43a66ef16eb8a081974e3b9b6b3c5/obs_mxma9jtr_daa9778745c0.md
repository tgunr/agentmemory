---
type: FileRead
title: Read activation_predicate function in platform_activation.py
description: Inspection of gateway/platform_activation.py evidence-gating logic
resource: agentmemory://observation/obs_mxma9jtr_daa9778745c0
tags: ["platform activation", "evidence gating", "credential pools", "fileread"]
timestamp: 2026-12-13T20:15:24.831036+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

A grep exposed the implementation of activation_predicate, which gates whether a platform adapter is loaded based on config, env, credential pools, and registry-declared evidence. This is core to conditional platform activation in the gateway.

## Facts
- File: ~/.hermes/hermes-agent/gateway/platform_activation.py
- activation_predicate defined at line 99, returns a has_evidence(name) callable
- Accepts yaml_cfg, platform_names, home, registry parameters; home defaults to active Hermes home
- Loads yaml_cfg via read_yaml_layers when omitted; reads legacy gateway json and credential pools from home
- has_evidence returns True if platform name matches config blocks or credential pool names
- Checks env vars by prefix (NAME_) and registry-declared activation env vars
- configured_plugin_entries follows at line 137 for plugin entries with activation evidence

## Concepts
- platform activation
- evidence gating
- credential pools

## Files
- `~/.hermes/hermes-agent/gateway/platform_activation.py`

_Importance: 5 · Confidence: 1_
