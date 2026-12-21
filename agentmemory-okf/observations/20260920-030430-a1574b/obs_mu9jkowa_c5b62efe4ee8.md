---
type: discovery
title: Hermes Plugin Management skill documentation
description: Retrieved via skill_view for name: hermes-plugin-management
resource: agentmemory://observation/obs_mu9jkowa_c5b62efe4ee8
tags: ["Hermes plugin management", "Plugin registration and discovery", "config.yaml allow-list deny-list", "hermes plugins doctor bug", "discovery"]
timestamp: 2026-09-20T08:15:53.844950+00:00
source: agentmemory
session_id: 20260920_030430_a1574b
importance: 5
confidence: 1
---
# Summary

Viewed the hermes-plugin-management skill documentation, which explains how Hermes plugin registration works, how disabled/enabled config lists gate loading, and a known bug where hermes plugins doctor reports false errors for category plugins like browser plugins because resolve_plugin_path() does not search those directories. The skill advises using hermes plugins list and enable/disable commands instead of trusting doctor output.

## Facts
- Skill name: hermes-plugin-management, category: devops, description: Enable/disable Hermes plugins; fix false doctor errors.
- Hermes loads plugins from hermes-agent/plugins/<category>/<vendor>/ with plugin.yaml manifest and register(ctx) entry point; discovery is recursive.
- Loading is gated by plugins.disabled (explicit deny-list, always wins) and plugins.enabled (opt-in allow-list) in config.yaml.
- Config lists are read from both global ~/.hermes/config.yaml and active profile profiles/<name>/config.yaml; profile disable overrides global enable.
- hermes plugins enable/disable add/remove names from these lists; changes take effect on next session/restart.
- hermes plugins doctor has a path-resolution bug: resolve_plugin_path() in hermes_cli/plugin_dev.py does not check <bundled>/browser/ or other non-platform/model-provider categories, causing false "not found" errors.
- Doctor errors for category plugins are not registration failures; verify with hermes plugins list and runtime loader _resolve_plugin_key_and_source in plugins_cmd.py.
- Verification: check list status reads enabled, match browser.cloud_provider with plugin provides_browser_providers, restart Hermes session.

## Concepts
- Hermes plugin management
- Plugin registration and discovery
- config.yaml allow-list deny-list
- hermes plugins doctor bug

## Files
- `hermes_cli/plugin_dev.py`
- `plugins_cmd.py`
- `~/.hermes/config.yaml`
- `profiles/<name>/config.yaml`

_Importance: 5 · Confidence: 1_
