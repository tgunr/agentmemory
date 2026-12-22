---
type: file_edit
title: Revised Ollama teardown scoping in TurboQuant skill
description: SKILL.md updated after a direct user decision to tear down Ollama on model switches but not on /tq-stop
resource: agentmemory://observation/obs_mta9ahtx_6f1ee5b1d97b
tags: ["Ollama lifecycle management", "launchctl unload and pkill process cleanup", "TurboQuant MLX serving", "model-switch RAM management", "SillyTavern concurrent roleplay", "shell script teardown functions", "file_edit"]
timestamp: 2026-08-26T15:36:05.824414+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 8
confidence: 1
---
# Summary

A skill-document patch corrected the Ollama teardown guidance to match the user's explicit decision: model switches 8/14/27 kill Ollama to free RAM, while /tq-stop leaves it running for concurrent SillyTavern use. The change reverses the earlier stop-only scoping and adds a diagnostic rule for lingering Ollama RAM after a switch.

## Facts
- Patch replaced the old stop-only fix note in /Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md with a note saying the fix was applied to tq_switch.sh then reversed per a direct user decision, so tear_down_ollama exists and is called only in switch paths 8/14/27, not in /tq-stop.
- tear_down_ollama sets OLLA_LA=/Users/davec/Library/LaunchAgents/net.polymicro.ollama.plist, runs launchctl unload on it, pkills 'ollama serve', 'Ollama.app/Contents/Resources/llama-server', and 'Ollama.app/Contents/MacOS/Ollama', then sleeps 2 seconds.
- Rationale: a 32 GB Mac cannot hold Ollama and the 27B TurboQuant model at once, so each model switch tears Ollama down to free RAM for the incoming TQ model.
- Ollama is used concurrently for SillyTavern roleplay; /tq-stop only unloads the TQ model from RAM and restores the cloud model, so it must leave Ollama running.
- Troubleshooting rule: if Ollama is still eating RAM after switching to /tq14, the bug is a missing tear_down_ollama in the switch path, not in stop.
- Patch result reported success, linter skipped for .md, and a warning that sibling subagent 2b5c0aad-1d73-435a-87dc-d91f4f7d267d had modified the file but this agent never read it.

## Concepts
- Ollama lifecycle management
- launchctl unload and pkill process cleanup
- TurboQuant MLX serving
- model-switch RAM management
- SillyTavern concurrent roleplay
- shell script teardown functions

## Files
- `/Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md`

_Importance: 8 · Confidence: 1_
