---
type: file_edit
title: Documented separate Ollama lifecycle and scoped tq_switch teardown
description: Patch to /Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md
resource: agentmemory://observation/obs_mta8tit3_96fff7d22c23
tags: ["Ollama lifecycle", "TurboQuant MLX serving", "tq_switch.sh teardown scoping", "macOS launchd LaunchAgent", "port separation 8000 versus 11434", "process cleanup with pkill", "file_edit"]
timestamp: 2026-08-26T15:22:53.900077+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 7
confidence: 1
---
# Summary

The patch updated a skill document to record that Ollama is independent of the TurboQuant :8000 server and needs a dedicated teardown only for /tq-stop. This matters because it prevents a bare stop command from leaving Ollama running while also preventing model-switch commands from killing a concurrently used Ollama service.

## Facts
- Edited the TurboQuant MLX serving skill doc to add section 6 explaining that Ollama has a separate lifecycle from TurboQuant: ollama serve listens on :11434 and Ollama.app runs llama-server child instances on high ephemeral ports, while TurboQuant serve is on :8000.
- Ollama is launched via ~/Library/LaunchAgents/net.polymicro.ollama.plist (KeepAlive, Disabled) and/or Ollama.app itself, not by com.turboquant.serve.
- The existing tear_down() in tq_switch.sh only kills turboquant_mlx.serve and turboquant-serve-vlm, so a bare /tq-stop historically left Ollama and its :11434 daemon running.
- The documented fix adds tear_down_ollama() and calls it only in the stop case; it unloads the Ollama LaunchAgent and pkills ollama serve, Ollama llama-server, and the Ollama app binary, then waits 2 seconds.
- The kill must not be added to the shared tear_down() used by /tq14, /tq8, and /tq27 because Ollama is used concurrently, such as in SillyTavern roleplay; /tq-stop is the only path that should tear it down.
- Diagnosis guidance says ps aux | grep ollama shows the ollama serve daemon parented to launchd PID 1 as a manual orphan plus a llama-server child; kill the llama-server child first, then the serve daemon. Persistent PID churn without :11434 re-binding indicates a stale background instance, and a clean pkill -f ollama serve stops it with no loaded launchd job, root daemon, or login item relaunching it.
- The patch also adds a pitfall warning that Ollama survives /tq-stop unless explicitly torn down, the stop case must call tear_down_ollama rather than ad hoc pkill, and moving the kill into shared tear_down would kill Ollama mid-roleplay on every /tq14.

## Concepts
- Ollama lifecycle
- TurboQuant MLX serving
- tq_switch.sh teardown scoping
- macOS launchd LaunchAgent
- port separation 8000 versus 11434
- process cleanup with pkill

## Files
- `/Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md`

_Importance: 7 · Confidence: 1_
