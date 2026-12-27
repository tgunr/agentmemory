---
type: CommandRun
title: Inspected global Hermes model and provider config
description: Checked default model, provider, and inference endpoint via hermes config get
resource: agentmemory://observation/obs_mt5jlipt_5aca514fd8aa
tags: ["Hermes configuration", "model provider routing", "inference API base_url", "commandrun"]
timestamp: 2026-08-23T08:25:44.921013+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 2
confidence: 1
---
# Summary

The agent inspected global Hermes configuration to identify the active model and provider. It found tencent/hy3:free routed through the nous inference API, but the config lookup reported a nonzero status in the echoed exit line even though the terminal command completed successfully.

## Facts
- Global default model is tencent/hy3:free.
- Provider is set to nous.
- base_url is https://inference-api.nousresearch.com/v1.
- ollama_num_ctx is 65536.
- The command echoed an exit status of 1 after the provider lookup, while the tool itself returned exit_code 0.

## Concepts
- Hermes configuration
- model provider routing
- inference API base_url

_Importance: 2 · Confidence: 1_
