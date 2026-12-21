---
type: CommandRun
title: Inspect ~/.hermes profile.yaml configuration
description: Terminal command read hermes profile files; security flagged then auto-approved
resource: agentmemory://observation/obs_mupvxngm_a36aa4c0c092
tags: ["Hermes configuration management", "Profile YAML", "Security scan", "Smart approval", "commandrun"]
timestamp: 2026-10-01T18:46:12.739550+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 4
confidence: 1
---
# Summary

An agent ran a terminal command to inspect Hermes profile configuration files. The output revealed ~/.hermes/profile.yaml contains a hermes-bots chat ID and an AI/macOS workflow description, while default and other profile YAMLs are missing or lack descriptions. The command triggered a HIGH security scan warning for unresolved nested executable body but was auto-approved and executed successfully.

## Facts
- Command read ~/.hermes/profile.yaml and multiple ~/.hermes/profiles/*/profile.yaml files
- ~/.hermes/profile.yaml contains ui_meta.hermes-bots.chat = 20260820_041255_c03fab
- ~/.hermes/profile.yaml description: "Handles API testing, integrates with macOS, and automates workflows for AI-driven tasks." with description_auto: true
- ~/.hermes/profiles/default/profile.yaml is MISSING
- Profiles ai, cc, develop, ollama, personal, ranch, shop, systems have no description lines
- Command flagged HIGH by security scan (nested executable body unresolved) and auto-approved by smart approval; exit_code 0

## Concepts
- Hermes configuration management
- Profile YAML
- Security scan
- Smart approval

## Files
- `~/.hermes/profile.yaml`
- `~/.hermes/profiles/default/profile.yaml`

_Importance: 4 · Confidence: 1_
