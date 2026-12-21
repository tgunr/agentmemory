---
type: Search
title: Inspected Hermes provider config architecture in providers.py and config.py
description: Terminal grep of /Volumes/AI/hermes-agent/hermes_cli/providers.py and config.py for provider/base_url/api_key handling
resource: agentmemory://observation/obs_msal47vb_b3c91229bdd4
tags: ["providers catalog", "models.dev", "base_url_override", "env var override", "config.yaml providers section", "config parsing failure handling", "managed install detection", "search"]
timestamp: 2026-08-01T16:27:26.032829+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 3
confidence: 1
---
# Summary

An agent inspected the Hermes CLI's provider configuration code to understand how provider base URLs, API keys, and auth types are defined and overridden. The findings reveal a models.dev-backed catalog with per-provider overlays and env var overrides, alongside config parsing and managed-install helpers. This is relevant for debugging or extending provider/base URL configuration behavior.

## Facts
- providers.py documents a 109+ provider catalog sourced from models.dev containing base URLs, env vars, and display names; user-defined providers come from a providers: section in config.yaml.
- providers.py imports base_url_host_matches and base_url_hostname from utils.
- A HermesOverlay dataclass defines auth_type (api_key | oauth_device_code | oauth_external | external_process), base_url_override (override when models.dev URL is wrong/missing), and base_url_env_var (env var for user-custom base URL).
- Example entries: OpenRouter uses moa://local with OPENROUTER_BASE_URL; openai-api uses https://api.openai.com/v1 with OPENAI_BASE_URL; x.ai uses https://api.x.ai/v1 with XAI_BASE_URL; Qwen portal.qwen.ai/v1 with HERMES_QWEN_BASE_URL; LM Studio http://127.0.0.1:1234/v1 with LM_BASE_URL; Copilot acp://copilot with COPILOT_ACP_BASE_URL; StepFun https://api.stepfun.ai/step_plan/v1 with STEPFUN_BASE_URL; MiniMax https://api.minimax.io/anthropic with MINIMAX_CN_BASE_URL (plus MINIMAX_BASE_URL).
- Other provider entries include GLM, Kimi, DeepSeek, DashScope, Alibaba Coding Plan, OpenCode Zen/Go, Kilocode, Hugging Face, Novita, and NVIDIA (https://integrate.api.nvidia.com/v1), each with base_url_env_var overrides.
- config.py includes helpers _backup_corrupt_config, _warn_config_parse_failure, _reject_denylisted_env_var, get_managed_system, detect_install_method, is_uv_tool_install, recommended_update_command, and managed_error.
- config.py warns that auxiliary providers, fallback chain, and model overrides are IGNORED when config parsing fails, and contains denylisted env var rejection plus managed/update install logic.
- The grep output was truncated at the end, so some config.py contents beyond install/container helpers were not captured.

## Concepts
- providers catalog
- models.dev
- base_url_override
- env var override
- config.yaml providers section
- config parsing failure handling
- managed install detection

## Files
- `/Volumes/AI/hermes-agent/hermes_cli/providers.py`
- `/Volumes/AI/hermes-agent/hermes_cli/config.py`

_Importance: 3 · Confidence: 1_
