---
type: Observation
title: Memory entries updated: compaction params, AgentMemory topology, PYTHONPATH caveat
description: 3 patch/add operations written to the memory store; store at 99% capacity (4,094/4,096 chars, 17 entries)
resource: agentmemory://observation/obs_mxw05v6r_b27ca3ba3c9b
tags: ["memory compaction (fast-jev prune-only, TYPESAFE jev-latest)", "auxiliary.compression.context_length trigger cap", "LLM summary engine selection and cost per million tokens", "AgentMemory MCP server via ssh tunnel LaunchAgent", "PYTHONPATH leakage into GUI apps breaking PIL", "launchctl service management on macOS mini", "observation"]
timestamp: 2026-12-20T15:30:18.531364+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 7
confidence: 1
---
# Summary

The agent patched two memory entries and added one new note about the PYTHONPATH/PIL issue, recording final compaction engine parameters and the single-instance AgentMemory deployment reachable via an ssh tunnel LaunchAgent. The write succeeded but the memory store is essentially full (2 chars free), which constrains further updates.

## Facts
- Entry 1 (Compaction) patched: engine is fast-jev prune-only, TYPESAFE jev-latest, 25K state cap; its trigger is still capped by auxiliary.compression.context_length (262144 → 262K) and JEV's own 0.5x ratio needs at least 500K context.
- Entry 1 summary engine clarified: google/gemini-3.6-flash on 1M windows (1.05M, $0.375/$1.875 per M); kilo-auto/small at 262K ($0.05/$0.40 per M).
- Entry 2 (Hermes 2-Mac) patched: viewer=pro.local (GUI), agent runtime on mini.local (32GB); gateway ~540MB on mini — DO NOT kill, restart via launchctl; /Volumes/AI and /Volumes/work mounted via INTERACTIVE tab.
- Entry 2 AgentMemory topology: exactly ONE instance on pve 10.1.2.1:3111 (viewer :3113, user systemd mcp-agentmemory.service); mini reaches it through ssh tunnel LaunchAgent com.davec.agentmemory-tunnel (127.0.0.1:3111 → pve.local:3111); mini's local iii engine is retired.
- New entry added: agent shell exports PYTHONPATH= (Hermes py3.14 site-packages); GUI apps launched from it inherit it and break PIL — launch with `env -u PYTHONPATH open …`.
- Memory write reported success with 99% usage (4,094/4,096 chars), so only ~2 chars of headroom remain before writes fail.

## Concepts
- memory compaction (fast-jev prune-only, TYPESAFE jev-latest)
- auxiliary.compression.context_length trigger cap
- LLM summary engine selection and cost per million tokens
- AgentMemory MCP server via ssh tunnel LaunchAgent
- PYTHONPATH leakage into GUI apps breaking PIL
- launchctl service management on macOS mini

_Importance: 7 · Confidence: 1_
