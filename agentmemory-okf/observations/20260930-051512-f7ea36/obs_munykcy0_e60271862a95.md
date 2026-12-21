---
type: discovery
title: Located status-bar field allow-list logic in hermes_cli
description: grep of config.py and cli_status_bar_mixin.py reveals how display.status_bar.fields controls visibility
resource: agentmemory://observation/obs_munykcy0_e60271862a95
tags: ["status bar fields configuration", "hermes-agent CLI", "display.status_bar.fields", "CLI_CONFIG", "config caching / memoization", "opt-in UI fields", "状态栏字段配置", "discovery"]
timestamp: 2026-09-30T10:24:19.077751+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 5
confidence: 1
---
# Summary

While investigating status-bar configuration in the hermes-agent repo, the grep showed that config.py's `_ALLOWED` entries concern messaging-channel env vars rather than status-bar fields. The relevant implementation lives in `_get_status_bar_field_set` in cli_status_bar_mixin.py, which caches a frozenset derived from `CLI_CONFIG["display"]["status_bar"]["fields"]` and documents all supported field names, noting git_branch and total_tokens require explicit opt-in. This matters for any change to status-bar rendering or field gating.

## Facts
- hermes_cli/config.py matches for "STATUS_BAR_FIELDS|_ALLOWED" are unrelated env-var allow-lists (SIGNAL_*, WEIXIN_*, QQ_*_ALLOWED_USERS, WHATSAPP_*, SLACK_*) — no STATUS_BAR_FIELDS constant exists there.
- hermes_cli/cli_status_bar_mixin.py:995 defines `_get_status_bar_field_set(self) -> Optional[frozenset]`, which reads `display.status_bar.fields` from module-level `CLI_CONFIG` (no per-render YAML parse).
- `None` result means not customized / show everything; order of fields is fixed and config controls visibility only.
- Documented fields: model, context_detail, context_pct, cache_hit, latency, tps, compressions, bg_tasks, bg_processes, bg_subagents, goal, git_branch, duration, prompt_elapsed, idle_since, focus, yolo, stash, battery, title, total_tokens.
- `git_branch` and `total_tokens` are opt-in only; line 246 comment notes git branch probe is opt-in via display.status_bar.fields.
- Method result is memoized via `_status_bar_field_set_cache` attribute check (`hasattr(self, "_status_bar_field_set_cache")`).
- Output was truncated by `head -8` and the second sed range stopped at the config lookup, before the fields set is built/validated.

## Concepts
- status bar fields configuration
- hermes-agent CLI
- display.status_bar.fields
- CLI_CONFIG
- config caching / memoization
- opt-in UI fields
- 状态栏字段配置

## Files
- `hermes_cli/cli_status_bar_mixin.py`
- `hermes_cli/config.py`

_Importance: 5 · Confidence: 1_
