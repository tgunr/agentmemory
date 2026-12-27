---
type: discovery
title: Described browser_vault tool capabilities
description: tool_describe returned schema for browser_vault secret management tool
resource: agentmemory://observation/obs_mxyp15m0_5555f3cce5c0
tags: ["password manager", "2FA / authenticator codes", "browser autofill", "credential handling", "browser_vault", "OnePassword", "Bitwarden", "discovery"]
timestamp: 2026-12-22T12:42:01.512010+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 5
confidence: 1
---
# Summary

A post_tool_call observation captured the tool_describe result for browser_vault, revealing its action schema and security constraints. The tool manages credentials and payment data without exposing secrets to the conversation, requiring origin matching for fills and explicit user confirmation for payments.

## Facts
- Tool: browser_vault — fills saved logins, 2FA codes, cards and addresses on the current browser page
- Actions: list, fill, save_login, enter_code, unlock
- Unlock backends: onepassword, bitwarden
- Targets: browser (managed automation browser), preview (Desktop in-app browser beside chat)
- list must be called first to obtain handles; locked password managers appear under `locked`
- fill is refused unless page origin matches the item
- Secrets never enter the conversation; never type, ask for or repeat passwords, card numbers, CVC or codes
- Stop on save_declined; never retry payment_declined
- save_login: user enters in masked prompt, Hermes saves and fills it
- enter_code: generated from saved authenticator key or asked of user; no_code_field means approve on their device

## Concepts
- password manager
- 2FA / authenticator codes
- browser autofill
- credential handling
- browser_vault
- OnePassword
- Bitwarden

_Importance: 5 · Confidence: 1_
