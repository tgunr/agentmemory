---
type: discovery
title: Viewed diy-legal-docs skill definition
description: skill_view retrieved ARAG DIY document interview skill details
resource: agentmemory://observation/obs_mw919sbj_ff5fec26f190
tags: ["legal document automation", "browser automation", "Keycloak SSO", "browser_vault credential handling", "PII local storage", "ARAG DIY Docs", "discovery"]
timestamp: 2026-11-09T09:02:56.668877+00:00
source: agentmemory
session_id: local-dea590cd4dd46651e8c68ac043e0db21e5690339106236d9f290001a269d363f
importance: 5
confidence: 1
---
# Summary

The agent retrieved the diy-legal-docs skill, which governs automating multi-step legal document interviews on sites like ARAG DIY Docs. The skill enforces security boundaries around credentials (browser_vault only), requires real-profile Chromium browsing with macOS LaunchServices configuration, mandates local PII storage instead of memory, and defines a Keycloak login flow with email OTP handling.

## Facts
- Skill name: diy-legal-docs, version 1.0.0, author Hermes Agent, license MIT
- Tags: legal, browser-automation, forms, estate-planning; related skills: browser-authentication, legal-evidence-documents
- Used for ARAG DIY Docs and LegalZoom-style will/POA/medical-release builders (Angular SPA behind Keycloak SSO)
- Requires real Chromium browser profile; macOS default browser set via LaunchServices plist, not swiftc alone
- Hard rules: never type passwords/cards/2FA; use browser_vault save_login/fill/enter_code; no e-signature/notarization/payment without explicit go-ahead
- Store answers in ~/Documents/<topic>-<site>.md, not memory tool (PII); write_file refuses paths containing "vault"
- ARAG Keycloak session expires ~15 min idle; each Continue persists the step
- Login: new_tab to auth.araglegal.com, browser_vault list/save_login, fill identifier, fill password via vault, choose OTP email radio, send code, enter_code via vault, verify

## Concepts
- legal document automation
- browser automation
- Keycloak SSO
- browser_vault credential handling
- PII local storage
- ARAG DIY Docs

_Importance: 5 · Confidence: 1_
