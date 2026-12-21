---
type: FileRead
title: Read gateway multiplex mode boot-verdict module
description: Read first 120 lines of hermes_cli/gateway_multiplex_mode.py
resource: agentmemory://observation/obs_mu5ff97w_70185fdfb608
tags: ["gateway multiplexing", "boot-time preflight", "config precedence", "per-profile gateways", "fileread"]
timestamp: 2026-09-17T11:08:37.090249+00:00
source: agentmemory
session_id: 20260917_060514_f04fa5
importance: 6
confidence: 1
---
# Summary

The file defines how the Hermes gateway decides whether to multiplex profiles when gateway.multiplex_profiles is unset, avoiding double-binding a fleet of per-profile gateways. It prefers recorded served profiles, then explicit config/env, and defaults to no multiplexing unless preflight permits. This matters because an implicit default-on change previously risked port conflicts and duplicate pollers on one bot token.

## Facts
- Module implements a boot-time verdict for an UNSET gateway.multiplex_profiles flag; the implicit default is a request that multiplexes only when the same preflight as `hermes gateway migrate --multiplex` would be safe.
- An explicit flag is never second-guessed: true multiplexes, false keeps per-profile gateways (--standalone pins it); a refusal is logged but not fatal, gateway starts standalone and the log names the blocker plus the migrate command.
- explicit_multiplex_flag() checks the GATEWAY_MULTIPLEX_PROFILES env override first, then top-level multiplex_profiles or gateway.multiplex_profiles in config.yaml via read_user_config_raw, parsing string tokens with _bool_token and returning None when unset.
- default_gateway_multiplexes() prefers the live gateway's recorded served_profiles from gateway_multiplex_served, otherwise falls back to the explicit flag, with unset yielding False.
- MultiplexDecision is a frozen dataclass with enabled, source ("config", "default", or "guard"), and optional reason; SINGLE_PROFILE_REASON is "only one profile exists (nothing to multiplex)".

## Concepts
- gateway multiplexing
- boot-time preflight
- config precedence
- per-profile gateways

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/gateway_multiplex_mode.py`

_Importance: 6 · Confidence: 1_
