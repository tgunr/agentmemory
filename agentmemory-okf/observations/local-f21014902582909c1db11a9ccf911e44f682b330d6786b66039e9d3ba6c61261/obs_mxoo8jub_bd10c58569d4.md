---
type: discovery
title: Tool Discovery: browser_vault
description: Inspecting browser_vault capabilities and parameters
resource: agentmemory://observation/obs_mxoo8jub_bd10c58569d4
tags: ["browser automation", "credential management", "2FA automation", "secure vault interaction", "discovery"]
timestamp: 2026-12-15T12:22:05.171152+00:00
source: agentmemory
session_id: local-f21014902582909c1db11a9ccf911e44f682b330d6786b66039e9d3ba6c61261
importance: 5
confidence: 1
---
# Summary

The agent investigated the documentation for the browser_vault tool to understand how to automate credential management and 2FA processes. This allows for secure interaction with web forms without exposing sensitive secrets to the LLM context.

## Facts
- browser_vault can perform actions: list, fill, save_login, enter_code, and unlock
- The tool handles saved logins, 2FA codes, cards, and addresses
- It supports backend unlocking for 1Password and Bitwarden
- Security constraint: Secrets never enter the conversation; the tool must not type or repeat passwords/sensitive data
- Target options include 'browser' (managed automation) and 'preview' (in-app desktop browser)

## Concepts
- browser automation
- credential management
- 2FA automation
- secure vault interaction

_Importance: 5 · Confidence: 1_
