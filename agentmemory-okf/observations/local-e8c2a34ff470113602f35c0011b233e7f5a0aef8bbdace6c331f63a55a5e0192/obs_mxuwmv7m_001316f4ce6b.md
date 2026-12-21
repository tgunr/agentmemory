---
type: Search
title: Locate "platforms" config defaults and gateway usage
description: grep across hermes_cli/config_defaults.py and gateway/config.py
resource: agentmemory://observation/obs_mxuwmv7m_001316f4ce6b
tags: ["platform config defaults", "per-platform streaming overrides", "gateway configuration loading", "plugin directory resolution", "configuration defaults", "Hermes agent config", "search"]
timestamp: 2026-12-19T21:03:47.074432+00:00
source: agentmemory
session_id: local-e8c2a34ff470113602f35c0011b233e7f5a0aef8bbdace6c331f63a55a5e0192
importance: 3
confidence: 1
---
# Summary

A grep located the "platforms" configuration key in both the CLI defaults and the gateway config module. The defaults file establishes per-platform streaming overrides (Telegram on, Discord/Slack off) as gap-fillers under a global streaming.enabled switch, while gateway/config.py provides plugin directory resolution, per-platform config lookup, serialization via to_dict, and loading via PlatformConfig.from_dict. This mapping of default vs. gateway config handling is useful for modifying per-platform settings.

## Facts
- Repo path: /home/davec/.hermes/hermes-agent
- hermes_cli/config_defaults.py:939 defines default "platforms" dict: telegram streaming True, discord streaming False, slack streaming False
- Comment notes Telegram has smooth native draft streaming (on) while Discord/Slack use edit-based streaming that flickers (off); these are gap-fillers only, explicit user values win, and global streaming.enabled master switch still gates everything
- gateway/config.py:310 builds platforms_dir = get_bundled_plugins_dir() / "platforms"
- gateway/config.py:460 reads platform_config = _dict_slot(_dict_slot(config, "platforms"), home.platform.value)
- gateway/config.py:803 serializes platforms as {p.value: c.to_dict() for p, c in self.platforms.items()}
- gateway/config.py:889 loads platforms via by_platform("platforms", PlatformConfig.from_dict, dicts_only=True)
- config_defaults.py:946+ defines runtime_footer config; enabled False, per-platform override display.platforms.<platform>.runtime_footer, opt-in extras latency and served_model
- Command exited 0 with no error; duration 153ms

## Concepts
- platform config defaults
- per-platform streaming overrides
- gateway configuration loading
- plugin directory resolution
- configuration defaults
- Hermes agent config

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/config_defaults.py`
- `/home/davec/.hermes/hermes-agent/gateway/config.py`

_Importance: 3 · Confidence: 1_
