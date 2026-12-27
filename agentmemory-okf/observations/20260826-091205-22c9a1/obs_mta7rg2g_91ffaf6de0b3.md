---
type: file_write
title: Wrote live model switch reference for local LLM skill
description: Skill local-llm-hermes-serving now documents /tq14, /tq27, /tq-stop behavior and model editing.
resource: agentmemory://observation/obs_mta7rg2g_91ffaf6de0b3
tags: ["local LLM serving", "TurboQuant MLX model weights", "Hermes gateway model configuration", "launchd LaunchAgent and kickstart bounce", "ruamel.yaml gotcha", "surgical YAML editing", "model switch scripts /tq14 /tq27 /tq-stop", "file_write"]
timestamp: 2026-08-26T14:53:17.462051+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 7
confidence: 1
---
# Summary

A skill reference was written to document and fix local model switching: /tq14 and /tq27 should start the matching TurboQuant server and also update Hermes's global model selector before bouncing the gateway. The document records the :8000 serving convention, model IDs, launch agent behavior, a surgical model_edit.py workaround, and the /tq-stop restore path.

## Facts
- Created/updated reference file /Users/davec/.hermes/skills/mlops/local-llm-hermes-serving/references/live-model-switch.md via skill_manage write_file for skill local-llm-hermes-serving; result success.
- Bug: /tq14 ran tq_switch.sh 14 and only started local 14B TurboQuant serve on :8000; it did not update Hermes model selector, so gateway kept using cloud model. A prior patcher crashed with TypeError: int + str and never shipped.
- Verified environment: all TurboQuant 8B/14B/27B sizes serve on :8000, not :8080/:8083; serve is model-agnostic; LaunchAgent com.turboquant.serve runs turboquant-serve.sh and reads marker ~/.hermes/turboquant-current-model to choose weights path.
- Model IDs on /v1/models: 14B /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4 with context 131072; 27B /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64 with context 262144; 8B .../qwen3-8b-tq4 with context 131072.
- Live gateway ai.hermes.gateway is launched without --profile, so it reads global ~/.hermes/config.yaml model: block, not a profile sub-config. ruamel.yaml is in hermes venv /Users/davec/.hermes/hermes-agent/.venv, not turboquant venv.
- Working tq_switch.sh flow: tear down com.turboquant.serve and pkill serve, sleep 4, write marker, launchctl load serve plist, wait for /v1/models, set Hermes model via model_edit.py, then bounce gateway with launchctl kickstart -k user/$(id -u)/ai.hermes.gateway; user domain not gui/ over SSH; KeepAlive self-heals; about 2s outage.
- /tq-stop restores cloud model default kilocode/tencent/hy3:free and provider kilocode, then bounces gateway.
- model_edit.py surgically edits only default, provider, base_url, context_length in the model block and preserves other sub-keys such as ollama_num_ctx; plain ruamel dump would re-flow command scalars and re-indent sequences and mangle the file.
- model_edit.py usage: model_edit.py config_path default provider base_url context_length. It regex-finds ^model:\n, appends a managed block at EOF if absent, replaces managed keys, preserves existing keys, and writes the config.
- Gotcha: ruamel YAML().load("/path") treats the string as YAML content and returns the path as a scalar; pass a stream such as y.load(open(path)).
- Observation includes an end-to-end verification section intended to define done behavior, but that section is truncated in the captured content.

## Concepts
- local LLM serving
- TurboQuant MLX model weights
- Hermes gateway model configuration
- launchd LaunchAgent and kickstart bounce
- ruamel.yaml gotcha
- surgical YAML editing
- model switch scripts /tq14 /tq27 /tq-stop

## Files
- `/Users/davec/.hermes/skills/mlops/local-llm-hermes-serving/references/live-model-switch.md`

_Importance: 7 · Confidence: 1_
