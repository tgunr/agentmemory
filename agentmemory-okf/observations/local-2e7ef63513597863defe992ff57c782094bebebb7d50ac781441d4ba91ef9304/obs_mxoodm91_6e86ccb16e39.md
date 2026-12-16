---
type: discovery
title: Search discovery: browser_vault tool
description: Search for login credential management capabilities
resource: agentmemory://observation/obs_mxoodm91_6e86ccb16e39
tags: ["credential management", "browser automation", "password vault", "browser_vault", "discovery"]
timestamp: 2026-12-15T12:26:01.573847+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 5
confidence: 1
---
# Summary

The agent performed a tool search for 'browser vault login credentials' to identify how to manage authentication data. It discovered the 'browser_vault' tool, which allows for listing and filling saved credentials, 2FA, and payment info while maintaining security through origin matching.

## Facts
- The tool 'browser_vault' is available via a browser plugin.
- Capabilities include: list (logins, cards, addresses), fill (writes identifiers/passwords/cards), and save_login.
- Security constraints: Secrets do not enter the conversation; fill actions require matching page origin.
- Locked password managers are listed under the 'locked' handle.

## Concepts
- credential management
- browser automation
- password vault
- browser_vault

_Importance: 5 · Confidence: 1_
