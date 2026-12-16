---
type: discovery
title: Tool Discovery: browser_vault
description: Description of the browser_vault tool capabilities
resource: agentmemory://observation/obs_mxoodqvb_7b8714c6ee66
tags: ["browser automation", "credential management", "2FA automation", "secure form filling", "discovery"]
timestamp: 2026-12-15T12:26:07.559603+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 3
confidence: 1
---
# Summary

The agent queried the description of the 'browser_vault' tool to understand its capabilities for managing credentials and automated form filling. This provides the necessary context for interacting with secure browser data without violating security protocols.

## Facts
- browser_vault allows filling saved logins, 2FA codes, cards, and addresses on the current browser page.
- Available actions: list, fill, save_login, enter_code, and unlock.
- Security restriction: Never type, ask for, or repeat passwords, card numbers, CVC, or codes.
- Supports backend unlocking for 1Password and Bitwarden.
- Action 'fill' requires the page origin to match the saved item.

## Concepts
- browser automation
- credential management
- 2FA automation
- secure form filling

_Importance: 3 · Confidence: 1_
