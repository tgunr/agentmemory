---
type: FileRead
title: Read moa and skills sections of ~/.hermes/config.yaml
description: Inspected config lines 495-560 for MoA presets and skill settings
resource: agentmemory://observation/obs_mtk5ry84_de02cf1e0166
tags: ["Mixture of Agents (MoA) config", "reference_models and aggregator preset", "free-tier model providers (nous, kilocode)", "skills external_dirs and disabled list", "YAML config inspection", "fileread"]
timestamp: 2026-09-02T13:55:23.520016+00:00
source: agentmemory
session_id: 20260902_080338_bb0260
importance: 4
confidence: 1
---
# Summary

Used a Python heredoc to print lines 495-560 of ~/.hermes/config.yaml, revealing the Mixture-of-Agents preset layout (free-mix default active, all-free-cloud disabled) and the skills subsystem settings. This documents which free-tier models Hermes fans out to and the skill enablement/disablement configuration.

## Facts
- MoA config has default_preset: free-mix; presets include "free-mix" (enabled: true) and "all-free-cloud" (enabled: false)
- free-mix reference_models: nous/tencent/hy3:free, nous/stepfun/step-3.7-flash:free, kilocode/kilo-auto/free
- free-mix aggregator: provider kilocode, model stepfun/step-3.7-flash:free
- MoA shared settings: degraded_reference_policy: loud, max_tokens: 4096, reference_max_tokens: 600, fanout: user_turn
- all-free-cloud references: nous/tencent/hy3:free and kilocode/poolside/laguna-s-2.1:free; same aggregator
- skills config: external_dirs = ~/sources/hermes-knowledge/skills; template_vars: true; inline_shell: false; inline_shell_timeout: 10; guard_agent_created: false; write_approval: false; creation_nudge_interval: 15
- skills.disabled list is long, starting with airtable, apple-reminders, arxiv, ascii-art, ascii-video, audiocraft-audio-generation, baoyu-infographic, blogwatcher, claude-code, claude-design, codex, design-md, excalidraw, findmy, heartmula, himalaya, llm-wiki, manim-video
- Read was done with a python3 heredoc printing 1-indexed line numbers; exit_code 0

## Concepts
- Mixture of Agents (MoA) config
- reference_models and aggregator preset
- free-tier model providers (nous, kilocode)
- skills external_dirs and disabled list
- YAML config inspection

## Files
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
