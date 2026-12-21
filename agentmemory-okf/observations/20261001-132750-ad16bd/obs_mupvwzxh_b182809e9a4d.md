---
type: CommandRun
title: Inspected kanban routing config and agent roster
description: Ran a Python diagnostic against hermes_cli.kanban_decompose in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mupvwzxh_b182809e9a4d
tags: ["kanban decomposition", "routing configuration", "agent profiles", "roster prompt", "commandrun"]
timestamp: 2026-10-01T18:45:42.241039+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 3
confidence: 1
---
# Summary

A diagnostic script loaded the kanban decomposition routing configuration and printed the roster prompt. Most agent profiles lack descriptions, which may cause routing ambiguities or fallback behavior when assigning tasks to those agents.

## Facts
- Routing orchestrator is "default" and default assignee is "default".
- Valid routing names are: ai, cc, default, designer, develop, ollama, personal, ranch, shop, systems.
- Only "default" and "designer" have descriptions; ai, cc, develop, ollama, personal, ranch, shop, systems are marked undescribed.
- Default description: "Handles API testing, integrates with macOS, and automates workflows for AI-driven tasks."
- Designer description: "Selecting a category for a design pattern used in CNC and Laser work projects".

## Concepts
- kanban decomposition
- routing configuration
- agent profiles
- roster prompt

_Importance: 3 · Confidence: 1_
