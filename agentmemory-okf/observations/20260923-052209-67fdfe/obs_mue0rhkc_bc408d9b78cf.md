---
type: CommandRun
title: Medium email sign-in attempt failed: email not recognized
description: Browser automation tried signing in to medium.com/m/signin with davec@mac.com; Medium rejected the address
resource: agentmemory://observation/obs_mue0rhkc_bc408d9b78cf
tags: ["Medium sign-in", "Medium 登录", "browser automation", "浏览器自动化", "email login failure", "登录失败", "React native input value setter", "DOM event dispatch", "commandrun"]
timestamp: 2026-09-23T11:28:09.129693+00:00
source: agentmemory
session_id: 20260923_052209_67fdfe
importance: 6
confidence: 1
---
# Summary

A fresh automated Medium sign-in attempt with davec@mac.com successfully located the email entry flow and injected the address using a React-compatible native value setter, but Medium replied that the email is not recognized, so the login cannot proceed with this address. The automation mechanics worked (entry button, input setting, Continue click), meaning the blocker is account existence, not selector or event handling. Next step is either supplying a different/registered Medium email (or Google/other sign-in option) or creating a new account.

## Facts
- Navigated to https://medium.com/m/signin and clicked the "Sign in with email" entry button (returned CLICKED_ENTRY).
- Set the email input via the native HTMLInputElement value setter plus a bubbling 'input' event; result printed SET:davec@mac.com.
- Clicked the "Continue" button and waited 4 seconds.
- Medium response: "Sorry, we didn't recognize that email. Would you like to sign in with a different email?"
- Page still shows Your email, "Remember me for faster sign in", Continue, "See all sign in options", and "create a new account".
- Hit the same wrong-email state previously; no password/OTP step was reached.
- Browser workspace: /Users/davec/.hermes/cache/browser-use/workspace/20260923_052209_67fdfe; timeout_s 120; exit_code 0.

## Concepts
- Medium sign-in
- Medium 登录
- browser automation
- 浏览器自动化
- email login failure
- 登录失败
- React native input value setter
- DOM event dispatch

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/20260923_052209_67fdfe`

_Importance: 6 · Confidence: 1_
