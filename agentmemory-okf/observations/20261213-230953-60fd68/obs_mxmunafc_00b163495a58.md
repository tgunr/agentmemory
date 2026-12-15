---
type: discovery
title: Explore Hermes Profile and Skill Directory Structure
description: Inspecting workspace contents and configuration settings in ~/.hermes
resource: agentmemory://observation/obs_mxmunafc_00b163495a58
tags: ["directory structure", "agent profiles", "skill directories", "Hermes configuration", "discovery"]
timestamp: 2026-12-14T05:45:58.152082+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 3
confidence: 1
---
# Summary

The agent performed a discovery command to map the filesystem structure of the Hermes environment. This identifies where various agent profiles, workspaces, skills, and external shared directories are located.

## Facts
- Profiles directory includes: ai, cc, systems, ollama, designer, and worker.
- The 'ai' profile workspace contains agent memory and MCP related files.
- The 'systems' profile contains cluster and network configuration directories (exo-cluster, mikrotik, pvedavec).
- Skills directory contains specialized directories like agent-memory-infrastructure and api-key-testing.
- config.yaml defines external_dirs as ~/.hermes/shared-skills.

## Concepts
- directory structure
- agent profiles
- skill directories
- Hermes configuration

## Files
- `~/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
