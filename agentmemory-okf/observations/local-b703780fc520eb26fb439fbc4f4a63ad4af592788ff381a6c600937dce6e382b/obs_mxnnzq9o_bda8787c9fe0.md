---
type: discovery
title: Discovery of Personal Assistant access skill
description: Inspecting 'personal-assistant:pa-access' skill documentation
resource: agentmemory://observation/obs_mxnnzq9o_bda8787c9fe0
tags: ["secure access management", "callback adapter pattern", "browserbase handoff", "1password integration", "auth middleware", "discovery"]
timestamp: 2026-12-14T19:27:27.420151+00:00
source: agentmemory
session_id: local-b703780fc520eb26fb439fbc4f4a63ad4af592788ff381a6c600937dce6e382b
importance: 6
confidence: 1
---
# Summary

The agent inspected the 'pa-access' skill to understand how to handle authentication and secure access via the Personal Assistant plugin. The skill provides a contract for using existing secure access tools and managing browser-based sessions without handling raw credentials.

## Facts
- The skill 'pa-access' routes Personal Assistant access through Secure Access, Browserbase, and 1Password.
- It relies on native tools: `secure_access_list`, `secure_access_check`, and `secure_access_materialize`.
- Python helper `personal_assistant.access.AccessManager` is a callback adapter for integration/testing, not a credential tool.
- Callback shapes include `secure_access_list`, `secure_access_check`, `secure_access_materialize`, `managed_create`, `managed_release`, `browserbase_handoff`, and `onepassword_resolver`.
- Security policy: Never ask for passwords in chat, never inspect secret file contents, and never persist handoff links.

## Concepts
- secure access management
- callback adapter pattern
- browserbase handoff
- 1password integration
- auth middleware

## Files
- `personal-assistant:pa-access`

_Importance: 6 · Confidence: 1_
