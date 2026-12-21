---
type: Search
title: Search of Amazon access login.py for entry points, prints, and headless usage
description: Code search in Playwright-based Amazon login module returned 73 matches (truncated)
resource: agentmemory://observation/obs_mxuvmm06_5ea4498a43d3
tags: ["Playwright persistent context", "头less browser login / headed automation", "Amazon login automation", "session detection selectors", "lazy import optional dependency", "code search", "search"]
timestamp: 2026-12-19T20:35:35.526313+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 3
confidence: 1
---
# Summary

A search of the Amazon access integration's login module surfaced its structure: selector-based session/challenge detection helpers, a lazy Playwright launcher using a headed persistent Chromium context, and the interactive_login entry point with a configurable timeout. The results were truncated at 73 matches, so the remainder of interactive_login (print/input prompts, timeout handling) was not shown. This context is useful for understanding browser login flow behavior and where headless mode or timeouts are controlled.

## Facts
- Tool: search_files with pattern print|input\(|timeout|def |raise|headless, context 2, on /home/davec/.hermes/skills/integrations/amazon-access/scripts/amazon-access/src/amazon_access/login.py
- total_count 73, results truncated (lower bound); hint suggests offset=50 for more
- Helper def _has(page, selectors: tuple[str, ...]) -> bool iterates selectors with try/except
- is_signed_in(page) returns _has(page, SIGNED_IN_SELECTORS) and not _has(page, SIGN_IN_SELECTORS)
- challenge_present(page) checks CHALLENGE_SELECTORS
- _playwright_launcher() lazily imports playwright.sync_api.sync_playwright; on ModuleNotFoundError raises AuthError instructing: pip install 'amazon-access[browser]' && playwright install chromium
- launch(profile_dir: Path, config: Config) uses manager.chromium.launch_persistent_context(user_data_dir=str(profile_dir), headless=False)
- On launch exception, manager.stop() is called then the exception re-raised
- The sync_playwright manager is kept alive by attaching it to the context as context._hermes_playwright
- _close_context(context) retrieves manager from context._hermes_playwright for shutdown
- interactive_login(config, store: KeychainSecretStore, *, timeout_s: int = DEFAULT_TIMEOUT_S, ...) is the main entry point, signature truncated

## Concepts
- Playwright persistent context
- 头less browser login / headed automation
- Amazon login automation
- session detection selectors
- lazy import optional dependency
- code search

## Files
- `/home/davec/.hermes/skills/integrations/amazon-access/scripts/amazon-access/src/amazon_access/login.py`

_Importance: 3 · Confidence: 1_
