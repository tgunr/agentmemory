---
type: CommandRun
title: Inspect Hermes profiles for turboquant config
description: Python script scanned /Users/davec/.hermes/profiles/*.yaml for quick_commands, turboquant providers, and active model provider
resource: agentmemory://observation/obs_mt9yt4pm_16ed046e3528
tags: ["Hermes profile configuration", "YAML config parsing", "turboquant MLX model switching", "quick_commands schema (list vs dict)", "commandrun"]
timestamp: 2026-08-26T10:42:39.511952+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

A Python script was run to audit Hermes profile configurations across all profile directories. It loaded each config.yaml, extracted quick_commands (supporting both list and dict shapes), identified turboquant provider models, and reported the active model provider per profile. The output reveals that only default, develop, and ollama profiles have turboquant models configured, and only develop and ollama have turboquant set as their active provider.

## Facts
- 9 profiles found: ai, cc, default, develop, ollama, personal, ranch, shop, systems
- All profiles define tq14 and tq27 quick commands pointing to tq_switch.sh with args 14 and 27
- default and develop profiles additionally define tq08 and tq08-stop quick commands; ollama defines tq08-stop only
- Active providers: ai=nous, cc=kilocode, default=None, develop=turboquant, ollama=turboquant, personal=kilocode, ranch=kilocode, shop=nous, systems=kilocode
- Turboquant models only configured in default, develop, and ollama profiles under provider key "turboquant"
- Model paths reference /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4, Qwen3.8-27B-tq4-g64, and qwen3-8b-tq4
- Script executed successfully, exit code 0, duration 11.04s, captured 3026 bytes of stdout

## Concepts
- Hermes profile configuration
- YAML config parsing
- turboquant MLX model switching
- quick_commands schema (list vs dict)

## Files
- `/Users/davec/.hermes/profiles/ai/config.yaml`
- `/Users/davec/.hermes/profiles/cc/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/develop/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/.hermes/profiles/personal/config.yaml`
- `/Users/davec/.hermes/profiles/ranch/config.yaml`
- `/Users/davec/.hermes/profiles/shop/config.yaml`
- `/Users/davec/.hermes/profiles/systems/config.yaml`

_Importance: 5 · Confidence: 1_
