---
type: Search
title: Profile config path lookup in hermes-agent codebase
description: Search across *.py in /Users/davec/.hermes/hermes-agent for profile config path patterns; 225 matches, truncated at 50
resource: agentmemory://observation/obs_mta0ghwa_d036f3e92be4
tags: ["profile configuration resolution", "config.yaml per-profile home", "gateway multiplex profiles", "profiles_to_serve", "TERMINAL_CWD launch profile behavior", "search"]
timestamp: 2026-08-26T11:28:49.304356+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 3
confidence: 1
---
# Summary

A code search located profile configuration handling across the TUI gateway, gateway slash commands, gateway config, and gateway run modules. The results establish how per-profile config.yaml paths are resolved and how multiplex profile routing is configured, which is relevant context for later edits to profile or gateway behavior. The result set was truncated (225 total), so further matches may exist beyond the first 50.

## Facts
- tui_gateway/server.py line ~1932 defines _profile_configured_cwd(profile_home: Path | None) -> str | None, which resolves a non-launch profile's terminal.cwd from its own config.yaml by reading Path(profile_home) / "config.yaml" (via hermes_cli.config._expand_env_vars and read_user_config_raw), returning None if the file or resolved directory does not exist.
- Comment explains the desktop app-global remote mode serves every profile from one backend, so the process-global TERMINAL_CWD belongs to the launch profile; non-launch profiles need per-profile cwd resolution.
- gateway/slash_commands.py line ~1815 builds config_path = (_command_profile_home or _hermes_home) / "config.yaml" and passes it to _load_gateway_config(config_path=config_path), loading model config from cfg.get("model", {}).
- gateway/config.py lines ~1276-1284 document a genuine 3-tier chain env > config.yaml > default False for gateway.multiplex_profiles, noting hosted deployments (Nous Portal / Fly) stamp the value and that an empty provisioned-but-unpopulated Fly secret must not shadow config (empty-secret trap).
- gateway/run.py line ~2201 defines SecondaryPortBindingConfigError(MultiplexConfigError) for a secondary profile conflicting with the multiplexer shared listener, and line ~2205 defines _multiplex_profile_homes(config) returning the authoritative profile set as list of (name, Path) using profiles_to_serve from hermes_cli.profiles; profile_homes is later used around line 15410.

## Concepts
- profile configuration resolution
- config.yaml per-profile home
- gateway multiplex profiles
- profiles_to_serve
- TERMINAL_CWD launch profile behavior

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/Users/davec/.hermes/hermes-agent/gateway/slash_commands.py`
- `/Users/davec/.hermes/hermes-agent/gateway/config.py`
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`

_Importance: 3 · Confidence: 1_
