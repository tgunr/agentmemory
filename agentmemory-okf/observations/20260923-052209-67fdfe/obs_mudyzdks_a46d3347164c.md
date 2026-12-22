---
type: CommandRun
title: browser_vault_list returns empty with Bitwarden backend error
description: post_tool_call hook observation
resource: agentmemory://observation/obs_mudyzdks_a46d3347164c
tags: ["browser vault", "Bitwarden", "browser_vault_list", "browser_vault_save_login", "password manager", "commandrun"]
timestamp: 2026-09-23T10:38:17.976975+00:00
source: agentmemory
session_id: 20260923_052209_67fdfe
importance: 2
confidence: 1
---
# Summary

The browser_vault_list tool was invoked via a post_tool_call hook with no parameters. It returned an empty list of saved logins alongside a hint directing users to browser_vault_save_login on login pages and warning against typing passwords in chat. A Bitwarden backend error suggests a JSON parsing issue, possibly indicating the vault backend is misconfigured or unreachable.

## Facts
- Tool called: browser_vault_list with empty input {}
- Response: success=true, items=[] (no saved logins)
- Hint advises using browser_vault_save_login on login pages; never type passwords or ask for them in chat
- Bitwarden backend error: "Expecting value: line 1 column 1 (char 0)" indicating JSON parsing failure

## Concepts
- browser vault
- Bitwarden
- browser_vault_list
- browser_vault_save_login
- password manager

_Importance: 2 · Confidence: 1_
