---
type: CommandRun
title: Medium login: clicked "Sign in with Apple", redirected to Apple auth
description: browser_exec script expanded sign-in options and selected Apple SSO
resource: agentmemory://observation/obs_mue0s4uo_8d58d2bc1cd4
tags: ["Sign in with Apple", "OAuth authorize redirect", "browser automation", "Medium login flow", "SSO", "commandrun"]
timestamp: 2026-09-23T11:28:39.308203+00:00
source: agentmemory
session_id: 20260923_052209_67fdfe
importance: 4
confidence: 1
---
# Summary

The automated browser opened Medium's expanded sign-in menu and clicked "Sign in with Apple", which redirected to Apple's OAuth authorize endpoint (appleid.apple.com) using client_id com.medium and a form_post response mode. This confirms the Apple SSO flow is reachable programmatically up to the Apple credential entry screen.

## Facts
- Medium sign-in options page exposed buttons: Sign in with Google, LinkedIn, Facebook, Apple, X, email, plus Create one/Get help/ToS/Privacy Policy
- Clicking the "see all sign in options" and Apple buttons succeeded; Apple button was detected via /apple/i match
- Navigation redirected to https://appleid.apple.com/auth/authorize with client_id=com.medium, redirect_uri=https://medium.com/m/redirect/apple, response_mode=form_post, response_type=code id_token, operation=login, scope=name email, and a state value prefixed "applehttps://medium.com/?source=loginloginremember_me"
- Resulting page title was "🐴 Sign in to Apple Account"
- Browser workspace path: /Users/davec/.hermes/cache/browser-use/workspace/20260923_052209_67fdfe

## Concepts
- Sign in with Apple
- OAuth authorize redirect
- browser automation
- Medium login flow
- SSO

_Importance: 4 · Confidence: 1_
