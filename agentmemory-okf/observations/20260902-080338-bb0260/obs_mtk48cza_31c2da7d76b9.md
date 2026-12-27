---
type: Search
title: Codebase search for MoA (Mixture of Agents) references
description: Searched ~/.hermes/hermes-agent for "moa"/"mixture" across .ts/.js/.md/.yaml/.json/.py files
resource: agentmemory://observation/obs_mtk48cza_31c2da7d76b9
tags: ["MoA virtual provider", "Mixture of Agents", "in-process facade", "provider routing", "search"]
timestamp: 2026-09-02T13:12:09.904392+00:00
source: agentmemory
session_id: 20260902_080338_bb0260
importance: 5
confidence: 1
---
# Summary

Repository-wide grep confirmed MoA is integrated as a virtual provider with an in-process facade (agent.moa_loop), reachable via "moa:<preset>" model strings, the /moa slash command, and a model picker entry. CLI handles one-shot vs session-switch semantics and restores prior model after a turn. Multiple touchpoints span run_agent.py, cli.py, and toolsets.py.

## Facts
- run_agent.py: MoA is a virtual provider whose client is an in-process facade; build_moa_facade imported from agent.moa_loop when provider == "moa"; moa_config parameter passed at agent init (~line 9222, 9718, 9773)
- run_agent.py: primary client is shared by codex-direct / MoA stream paths (~line 5692, 5742, 5799-5807)
- toolsets.py: moa listed in _DEFAULT_OFF_TOOLSETS comment (~line 487)
- cli.py: _normalize_moa_model maps "moa:<preset>" model strings to ("moa", preset) (~line 5094-5111)
- cli.py: "moa:" prefix wins over explicit --provider for -Q -m routing (~line 5396-5401)
- cli.py: /moa slash command is one-shot sugar; restores prior model after turn; sets requested_provider/provider to "moa", [REDACTED_SECRET], base_url="moa://local" (~line 13068-13103)
- cli.py: display-only events moa.reference and moa.aggregating rendered for MoA facade (~line 15013, 15032)
- cli.py: pending _moa_config / _pending_moa_disable_after_turn restored around turn execution (~line 17285-17316)

## Concepts
- MoA virtual provider
- Mixture of Agents
- in-process facade
- provider routing

## Files
- `/Users/davec/.hermes/hermes-agent/run_agent.py`
- `/Users/davec/.hermes/hermes-agent/toolsets.py`
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 5 · Confidence: 1_
