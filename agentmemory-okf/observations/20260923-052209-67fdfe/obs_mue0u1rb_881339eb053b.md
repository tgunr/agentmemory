---
type: Observation
title: Apple Sign in with Apple page inspected for Medium login
description: Browser check during Medium OAuth authorization flow
resource: agentmemory://observation/obs_mue0u1rb_881339eb053b
tags: ["Sign in with Apple", "OAuth authorization", "Medium login", "browser automation", "passkey authentication", "observation"]
timestamp: 2026-09-23T11:30:08.612068+00:00
source: agentmemory
session_id: 20260923_052209_67fdfe
importance: 2
confidence: 1
---
# Summary

The browser was inspected on Apple's authorization page for Medium's Sign in with Apple flow before password entry. The page confirmed the user was at Apple authentication with a prefilled Apple Account email and password fields available. This is useful for understanding the next step in an automated Medium login flow.

## Facts
- Browser was on https://appleid.apple.com/auth/authorize?client_id=com.medium&redirect_uri=https%3A%2F%2Fmedium.com%2Fm%2Fredirect%2Fapple&response_mode=form_post&response_type=code%20id_token&operation=login&scope=name%20email&state=applehttps%3A%2F%2Fmedium.com%2F%3Fsource%3Dloginloginremember_me
- Page showed Apple Account sign-in for Medium with fields for Email or Phone Number and Password, plus a Continue button and a Sign in with Passkey option requiring iOS 17 or later.
- The Email or Phone Number field (#account_name_text_field) was populated with davec@mac.com.
- Browser workspace path was /Users/davec/.hermes/cache/browser-use/workspace/20260923_052209_67fdfe.

## Concepts
- Sign in with Apple
- OAuth authorization
- Medium login
- browser automation
- passkey authentication

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/20260923_052209_67fdfe`

_Importance: 2 · Confidence: 1_
