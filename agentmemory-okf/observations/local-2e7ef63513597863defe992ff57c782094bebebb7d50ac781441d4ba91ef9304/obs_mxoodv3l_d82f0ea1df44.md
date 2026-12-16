---
type: discovery
title: List browser vault contents
description: Checking for saved credentials in the browser vault
resource: agentmemory://observation/obs_mxoodv3l_d82f0ea1df44
tags: ["browser vault", "credential management", "Bitwarden", "discovery"]
timestamp: 2026-12-15T12:26:13.041002+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 2
confidence: 1
---
# Summary

The agent queried the browser vault to check for existing credentials. No login items were found, and the Bitwarden backend is inaccessible for the current session.

## Facts
- The browser vault is currently empty (no saved logins).
- Bitwarden backend is present but locked and unavailable in this session.
- The tool provides a hint to use save_login on login pages.

## Concepts
- browser vault
- credential management
- Bitwarden

_Importance: 2 · Confidence: 1_
