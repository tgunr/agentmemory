---
type: file_write
title: Wrote skill reference on wiring provider keys into third-party clients
description: Created references/client-key-wiring.md with Zed/editor key-wiring guidance
resource: agentmemory://observation/obs_mwa4bopt_23ca74072e03
tags: ["provider key wiring", "OS keychain env var", "JSONC settings editing", "Zed API access", "environment propagation", "file_write"]
timestamp: 2026-11-10T03:16:10.331624+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 6
confidence: 1
---
# Summary

A new skill reference file was created capturing the workflow for wiring provider API keys into third-party GUI clients like Zed. It emphasizes discovering the client's real credential mechanism, deriving exact env var names from source, validating URL joining, ensuring GUI process env propagation, and verifying each hop before reporting success.

## Facts
- File written: references/client-key-wiring.md
- Documents that GUI clients often ignore api_key in settings JSON and use OS keychain plus derived env vars instead
- Zed derives env var as "{PROVIDER}_API_KEY" upper-snake-cased from provider id; provider block "Kilo" becomes KILO_API_KEY
- Zed joins api_url by appending "/chat/completions", so api_url must end at /v1
- macOS Dock-launched apps inherit env from login shell; export must go in ~/.zshenv, not ~/.zshrc, then fully relaunch app
- Single source of truth: read key from ~/.hermes/.env rather than copying into multiple dotfiles
- Settings files are JSONC; patch/write_file JSON validation rejects them, so edit via Python textual replace and validate by stripping // comments and trailing commas
- Authoritative field semantics come from client source on raw.githubusercontent.com, not schema URLs
- Feature blockers: Zed edit prediction needs FIM /completions endpoint, which gateways serving only chat/responses/messages cannot provide

## Concepts
- provider key wiring
- OS keychain env var
- JSONC settings editing
- Zed API access
- environment propagation

## Files
- `references/client-key-wiring.md`

_Importance: 6 · Confidence: 1_
