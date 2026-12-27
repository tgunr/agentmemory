---
type: CommandRun
title: Kilo API model auth test via terminal
description: Keychain lookup failed; free model returned HTTP 200 and balanced model returned HTTP 401
resource: agentmemory://observation/obs_muctauwi_4a260c097d14
tags: ["macOS keychain credential lookup", "Kilo AI API gateway", "model authentication tiers", "paid model access", "curl API testing", "commandrun"]
timestamp: 2026-09-22T15:11:29.773690+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

A terminal diagnostic checked whether a stored OpenWarp keychain credential could access two Kilo gateway model aliases. The free alias responded successfully while the balanced alias was blocked by paid-model authentication, showing different access requirements. The keychain lookup itself failed, so the test did not confirm the intended stored credential was used.

## Facts
- The command tried to load a generic password from the macOS keychain for service dev.openwarp.OpenWarp using security find-generic-password with an account UUID and -w; keychain search returned SecKeychainSearchCopyNext: The specified item could not be found in the keychain.
- A POST to https://api.kilo.ai/api/gateway/responses with model kilo-auto/free returned HTTP 200; response id was gen-1790089888-ooswouDUU0BX5y1ht66C, reported model was nex-agi/nex-n2.5-pro:free, status was incomplete, and output included reasoning text.
- A POST to the same endpoint with model kilo-auto/balanced returned HTTP 401 with error code PAID_MODEL_AUTH_REQUIRED, message You need to sign in to use this model., and error_type paid_model_auth_required.
- Both requests used a Bearer token from the shell variable KEY, JSON input say ok, max_output_tokens 16, and max-time 60; the terminal command exited with code 0.

## Concepts
- macOS keychain credential lookup
- Kilo AI API gateway
- model authentication tiers
- paid model access
- curl API testing

## Files
- `/tmp/v.free.json`
- `/tmp/v.bal.json`

_Importance: 5 · Confidence: 1_
