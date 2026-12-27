---
type: CommandRun
title: Inspected Hermes i18n keys and browser vault tool files
description: post_tool_call hook after execute_code ran terminal grep/sed commands
resource: agentmemory://observation/obs_mxymdl3e_fc52f723ad48
tags: ["i18n localization keys", "browser vault tool", "origin management", "Hermes desktop settings navigation", "commandrun"]
timestamp: 2026-12-22T11:27:42.602329+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

An execute_code call ran shell commands to inspect Hermes desktop localization and browser vault source files. The i18n en.ts file was grepped for nav settings and key-related keys, revealing English strings for Tools, Settings, Custom, API keys, Keyboard Shortcuts, and Passwords & Logins. The browser_vault_tool.py was partially read and browser_vault_context.py was grepped for origin-related configuration, indicating investigation into vault navigation keys and origin management logic.

## Facts
- Tool execute_code completed successfully in 6269ms with no error
- i18n file: ~/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts contains nav keys at lines 822-846
- keysTools='Tools' at line 831, keysSettings='Settings' at line 832, keysCustom='Custom' at line 833
- nav.apiKeys='Tools & Keys', nav.keybinds='Keyboard Shortcuts', nav.vault='Passwords & Logins'
- browser_vault_tool.py path: ~/.hermes/hermes-agent/tools/browser_vault_tool.py (header read, output truncated)
- browser_vault_context.py contains references to saved_origins, allowed_origins, origin

## Concepts
- i18n localization keys
- browser vault tool
- origin management
- Hermes desktop settings navigation

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`
- `~/.hermes/hermes-agent/tools/browser_vault_tool.py`
- `~/.hermes/hermes-agent/agent/browser_vault_context.py`

_Importance: 5 · Confidence: 1_
