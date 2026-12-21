---
type: Observation
title: Ollama management skill for Hermes context windows and launchd
description: Skill documentation for extending Ollama model context and startup on macOS
resource: agentmemory://observation/obs_mtoabqjq_8c64763b25ee
tags: ["Ollama management", "Modelfile", "num_ctx", "Hermes context_length", "ollama-launch discover_models", "launchd LaunchAgent", "external volume wait loop", "context mismatch error", "observation"]
timestamp: 2026-09-05T11:13:49.856778+00:00
source: agentmemory
session_id: 20260905_055824_590819
importance: 3
confidence: 1
---
# Summary

The skill was loaded to explain how Hermes handles Ollama context windows when a model reports too small a window. It documents creating a higher-context Modelfile variant and overriding Hermes metadata when needed, plus a macOS launchd setup and an external-volume startup pitfall.

## Facts
- The ollama-management skill is version 1.0.0 by Hermes Agent, license MIT, and covers local Ollama models, custom Modelfiles, and context window configuration in Hermes.
- Hermes Agent requires at least 64,000 tokens of context to function reliably; an Ollama model reported below that, such as qwen3:4B reporting 40,960, can cause Hermes initialization failure.
- Context limits have two parts: the architectural maximum the model can process and the Ollama configuration limit from num_ctx, which often defaults lower, such as 4K or 40K.
- To extend context, create a Modelfile with FROM set to the base model and PARAMETER num_ctx 131072, then run ollama create new_model_name -f path_to_modelfile and update Hermes to use the new variant.
- If a high-context variant is still rejected, Hermes may be reading baked-in metadata from Ollama's API; override the profile config.yaml by setting model.context_length to 131072 and providers.ollama-launch.discover_models to false to prevent re-probing the endpoint.
- For macOS, a recommended user LaunchAgent is ~/Library/LaunchAgents/com.davec.ollama-lan.plist, running /bin/bash /Users/davec/.ollama/start-ollama.sh with RunAtLoad and KeepAlive, ThrottleInterval 5, and logs at /Users/davec/Library/Logs/ollama-lan.out.log and /Users/davec/Library/Logs/ollama-lan.err.log; load it with launchctl load -w.
- A startup pitfall is an unbounded wait for /Volumes/AI/ollama/.ollama/models/blobs, which can make launchd respawn a stuck job and leave port 11434 unavailable; use a conditional check and set OLLAMA_MODELS_PATH to /Volumes/AI/ollama/.ollama/models when present, otherwise warn and use /Users/davec/.ollama/models with mkdir -p.

## Concepts
- Ollama management
- Modelfile
- num_ctx
- Hermes context_length
- ollama-launch discover_models
- launchd LaunchAgent
- external volume wait loop
- context mismatch error

## Files
- `~/Library/LaunchAgents/com.davec.ollama-lan.plist`
- `/Users/davec/.ollama/start-ollama.sh`
- `/Users/davec/Library/Logs/ollama-lan.out.log`
- `/Users/davec/Library/Logs/ollama-lan.err.log`
- `/Volumes/AI/ollama/.ollama/models/blobs`
- `/Users/davec/.ollama/models`

_Importance: 3 · Confidence: 1_
