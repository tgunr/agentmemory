---
type: CommandRun
title: Fetched Zed OpenAI-compatible provider source and grepped API key handling
description: Downloaded /tmp/zlm_oai.rs (703 lines) from zed-industries/zed main branch to inspect API key env/placeholder logic
resource: agentmemory://observation/obs_mwa48jca_6046ebbba854
tags: ["Zed editor", "Rust", "OpenAI-compatible API provider", "API key placeholder", "app state key lookup", "language_models provider", "commandrun"]
timestamp: 2026-11-10T03:13:43.396965+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 4
confidence: 1
---
# Summary

The command downloaded Zed's OpenAI-compatible language model provider source to a temp file and searched for API key, env var, and placeholder handling. The relevant results show a hardcoded placeholder API key, per-URL API key lookup through app state, and a setter method; no secrets or credentials were exposed in the output.

## Facts
- Downloaded https://raw.githubusercontent.com/zed-industries/zed/main/crates/language_models/src/provider/open_ai_compatible.rs to /tmp/zlm_oai.rs; file is 703 lines.
- Line 32 defines API_KEY_PLACEHOLDER: &str = "000000000000000000000000000000000000000000000000000" as a placeholder API key string.
- Lines 150-213 contain two fetch call sites that read (api_key, api_url, extra_headers) from app state via read_with and state.api_key_state.key(api_url), failing if the key is absent (let Some(api_key) = api_key else).
- Line 279 uses API_KEY_PLACEHOLDER in a request-related context.
- Lines 289-291 implement set_api_key(Option<String>, &mut App) that delegates to state.set_api_key(api_key, cx).

## Concepts
- Zed editor
- Rust
- OpenAI-compatible API provider
- API key placeholder
- app state key lookup
- language_models provider

## Files
- `/tmp/zlm_oai.rs`
- `crates/language_models/src/provider/open_ai_compatible.rs`

_Importance: 4 · Confidence: 1_
