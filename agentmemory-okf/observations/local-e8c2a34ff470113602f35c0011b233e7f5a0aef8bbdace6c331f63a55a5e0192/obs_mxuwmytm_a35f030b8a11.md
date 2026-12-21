---
type: FileRead
title: Inspect HomeChannel, ChannelOverride, and PlatformConfig in gateway/config.py
description: Read config dataclasses and home-channel persistence logic via sed and grep
resource: agentmemory://observation/obs_mxuwmytm_a35f030b8a11
tags: ["Python dataclasses", "config serialization (to_dict/from_dict)", "home channel persistence", "channel overrides", "Discord channel ID normalization", "platform configuration / gateway config", "relay-fronted adapter / GATEWAY_RELAY_URL", "fileread"]
timestamp: 2026-12-19T21:03:51.754255+00:00
source: agentmemory
session_id: local-e8c2a34ff470113602f35c0011b233e7f5a0aef8bbdace6c331f63a55a5e0192
importance: 3
confidence: 1
---
# Summary

The agent read gateway/config.py around lines 430-470 and grepped the PlatformConfig class definition (starting line 507) in the hermes-agent repo. This revealed the HomeChannel and ChannelOverride dataclasses, their serialization behavior, Discord channel-link normalization, and the platform-level config flags including relay-related runtime state. This matters for understanding how home channels are persisted and how relay-fronted adapters are kept from being spuriously enabled.

## Facts
- HomeChannel dataclass fields: platform (Platform), chat_id (str), name (str), thread_id (Optional[str]), user_id (Optional[str]), scope_id (Optional[str])
- thread_id routes a bare deliver="telegram" target to the topic where /sethome was run
- user_id and scope_id carry authenticated logical-target provenance; relay egress re-attaches them and the connector remains the authz boundary
- HomeChannel.__post_init__ normalizes Discord chat_id via discord_channel_id_from_link (Copy Link vs Copy Channel ID) at the shared home boundary so env, YAML and plugin-seeded homes agree
- HomeChannel.to_dict omits falsy optional keys (thread_id, user_id, scope_id); from_dict coerces optional values to str or None, defaulting name to "Home"
- persist_home_channel(home, *, enabled_if_new=False) loads config via hermes_cli.config, sets platforms.<platform>.home_channel, uses setdefault("enabled", True) only when enabled_if_new, and saves; avoids falsely enabling a Relay-fronted adapter
- ChannelOverride dataclass holds per-channel override (platforms.<name>.channel_overrides[channel_id]) with model, provider, system_prompt fields
- PlatformConfig (line 507) fields: enabled=False, token, api_key, home_channel, reply_to_mode="first" (off/first/all), gateway_restart_notification=True, typing_indicator=True, typing_status_text, channel_overrides dict, extra dict
- PlatformConfig includes runtime-only never-serialized state set when the GATEWAY_RELAY_URL relay-exclusive rule switched an enabled platform off
- Command exited cleanly with no error in 146 ms

## Concepts
- Python dataclasses
- config serialization (to_dict/from_dict)
- home channel persistence
- channel overrides
- Discord channel ID normalization
- platform configuration / gateway config
- relay-fronted adapter / GATEWAY_RELAY_URL

## Files
- `gateway/config.py`
- `hermes_cli/config.py`

_Importance: 3 · Confidence: 1_
