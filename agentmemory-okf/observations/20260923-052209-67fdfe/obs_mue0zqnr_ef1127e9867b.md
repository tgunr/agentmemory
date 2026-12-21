---
type: CommandRun
title: Confirm Apple sign-in page is active tab
description: Medium OAuth login flow verification via browser_exec
resource: agentmemory://observation/obs_mue0zqnr_ef1127e9867b
tags: ["OAuth authorization", "Apple Sign-In", "Medium login", "browser automation", "commandrun"]
timestamp: 2026-09-23T11:34:34.165177+00:00
source: agentmemory
session_id: 20260923_052209_67fdfe
importance: 3
confidence: 1
---
# Summary

The browser_exec tool ran page_info() to confirm the Apple sign-in page is the active tab. The retrieved URL shows Medium's OAuth authorization flow with Apple, requesting name and email scopes, verifying the login flow is correctly initiated.

## Facts
- Active tab URL: https://appleid.apple.com/auth/authorize?client_id=com.medium&redirect_uri=https%3A%2F%2Fmedium.com%2Fm%2Fredirect%2Fapple&response_mode=form_post&response_type=code%20id_token&operation=login&scope=name%20email&state=applehttps%3A%2F%2Fmedium.com%2F%3Fsource%3Dloginloginremember_me
- OAuth client_id is com.medium, redirect_uri points to medium.com/m/redirect/apple
- Operation is login with scope name email
- Command executed successfully with exit_code 0
- Workspace: /Users/davec/.hermes/cache/browser-use/workspace/20260923_052209_67fdfe

## Concepts
- OAuth authorization
- Apple Sign-In
- Medium login
- browser automation

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/20260923_052209_67fdfe`

_Importance: 3 · Confidence: 1_
