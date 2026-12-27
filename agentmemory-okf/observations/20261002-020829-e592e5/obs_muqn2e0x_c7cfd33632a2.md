---
type: CommandRun
title: Inspected Hermes profile project registries
description: Checked ~/.hermes/profiles/*/projects.yaml for project lists
resource: agentmemory://observation/obs_muqn2e0x_c7cfd33632a2
tags: ["Hermes profiles", "projects.yaml", "project registry", "profile configuration", "commandrun"]
timestamp: 2026-10-02T07:25:43.423184+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 2
confidence: 1
---
# Summary

A shell loop checked project registry files across multiple Hermes profiles, reporting file sizes and project entries. Four profiles have project configurations while six have none, which helps profile-specific project discovery.

## Facts
- ~/.hermes/profiles/ai/projects.yaml is 6430 bytes and lists AgentMemory, hermes-agent, EXO, Comfy, MCP, Ollama, demo-workspace, and demo2.
- ~/.hermes/profiles/cc/projects.yaml is 5298 bytes and lists USPIS, Aspire, coins, uv, eufy, epoxy, self-leveling-bed, Texas 3 Color, and mold-design.
- ~/.hermes/profiles/default/projects.yaml is 4997 bytes and lists exo-cluster, TiltPal, GridFinity, TurboQuant-MLX, and CarltonCrafted.
- ~/.hermes/profiles/personal/projects.yaml is 759 bytes and lists recipes.
- The profiles designer, ollama, ranch, shop, systems, and worker have no projects.yaml file.
- The shell command completed with exit code 0.

## Concepts
- Hermes profiles
- projects.yaml
- project registry
- profile configuration

## Files
- `~/.hermes/profiles/ai/projects.yaml`
- `~/.hermes/profiles/cc/projects.yaml`
- `~/.hermes/profiles/default/projects.yaml`
- `~/.hermes/profiles/personal/projects.yaml`

_Importance: 2 · Confidence: 1_
