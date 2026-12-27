---
type: FileRead
title: Read api-access skill reference: client key wiring
description: Guide for wiring provider API keys into third-party clients like Zed/editors/GUIs
resource: agentmemory://observation/obs_mwa4bs22_d1528b0832fa
tags: ["API key wiring", "third-party client configuration", "Zed editor", "environment variables", "JSONC editing", "fileread"]
timestamp: 2026-11-10T03:16:14.663926+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 5
confidence: 1
---
# Summary

The api-access skill's client-key-wiring reference explains that third-party clients often ignore keys pasted into settings files and instead require a precisely named env var reachable by the GUI process. It details Zed-specific derivation rules (env var naming, /v1 base URL suffix, login-shell env via ~/.zshenv) plus verification and JSONC editing cautions, and notes feature-level gaps like FIM /completions support.

## Facts
- Read client's provider-key mechanism from source/docs, not config file shape; GUI apps often use OS keychain plus a derived env var, ignoring JSON-pasted keys.
- Zed derives env var as "{PROVIDER}_API_KEY" upper-snake-cased from provider id (e.g., provider block "Kilo" -> KILO_API_KEY).
- Zed appends "/chat/completions" to api_url, so api_url must end at "/v1", not full endpoint or gateway root.
- On macOS, Dock-launched apps lack shell env; Zed spawns a login shell, so export key in ~/.zshenv (not ~/.zshrc) and fully quit/relaunch app.
- Single source of truth: read key from ~/.hermes/.env into the env var; verify each hop separately (curl key->endpoint, env->login shell).
- Client settings are usually JSONC; patch/write_file tools reject invalid JSON, so edit via Python textual replace and re-validate by stripping comments/trailing commas.
- Vendor doc markdown and raw.githubusercontent.com source are authoritative for field/env-var/URL semantics; schema URLs are unreliable.
- Feature-level blockers exist: Zed edit prediction uses FIM /completions endpoint, so a chat-only key/gateway may not support all features.

## Concepts
- API key wiring
- third-party client configuration
- Zed editor
- environment variables
- JSONC editing

## Files
- `references/client-key-wiring.md`

_Importance: 5 · Confidence: 1_
