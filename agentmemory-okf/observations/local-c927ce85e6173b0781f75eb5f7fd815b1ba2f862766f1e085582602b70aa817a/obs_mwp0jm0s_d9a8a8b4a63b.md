---
type: discovery
title: Skill Discovery: diy-legal-docs
description: Reviewing capabilities for automated legal document form filling
resource: agentmemory://observation/obs_mwp0jm0s_d9a8a8b4a63b
tags: ["browser automation", "PII protection", "Keycloak SSO", "form filling", "macOS LaunchServices", "discovery"]
timestamp: 2026-11-20T13:26:54.255828+00:00
source: agentmemory
session_id: local-c927ce85e6173b0781f75eb5f7fd815b1ba2f862766f1e085582602b70aa817a
importance: 5
confidence: 1
---
# Summary

The agent retrieved the 'diy-legal-docs' skill definition. This skill provides a specialized framework for driving browser-based legal questionnaires while strictly adhering to PII protection and security protocols regarding credentials and e-signatures.

## Facts
- Skill name: diy-legal-docs
- Purpose: Automating interview-style legal document sites (e.g., ARAG DIY Docs, LegalZoom style) using the user's real browser profile.
- Security Rule: Never type passwords, card numbers, or 2FA; use browser_vault instead.
- PII Handling: Store answers in local markdown files (e.g., ~/Documents/topic-site.md) rather than the 'memory' tool to avoid PII injection in sessions.
- macOS Requirement: Requires Chromium-based browser; provides a technical workaround via plistlib/LaunchServices to set Chrome as default if needed.
- Login Flow: Specifically handles Keycloak SSO with OTP (email/SMS) selection steps.

## Concepts
- browser automation
- PII protection
- Keycloak SSO
- form filling
- macOS LaunchServices

## Files
- `~/Documents/<topic>-<site>.md`

_Importance: 5 · Confidence: 1_
