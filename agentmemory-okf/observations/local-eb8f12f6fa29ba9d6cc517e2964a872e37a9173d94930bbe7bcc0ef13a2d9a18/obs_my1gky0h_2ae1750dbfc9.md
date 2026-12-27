---
type: CommandRun
title: Read amazon-access secrets.py keychain storage module
description: Inspected repository layout and secret-storage implementation under ~/.hermes/amazon-access-src/amazon-access
resource: agentmemory://observation/obs_my1gky0h_2ae1750dbfc9
tags: ["keychain secret storage", "SecretName enum closed set", "HMAC confirmation tokens", "audit log chaining", "TOTP MFA opt-in", "subprocess runner abstraction", "commandrun"]
timestamp: 2026-12-24T11:08:46.769088+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 2
confidence: 1
---
# Summary

The command listed the amazon-access repository and read the first part of its secret-storage module. The code enforces a closed set of keychain secret names and keeps secrets out of files and logs, which is central to the project's security design. This context is useful before modifying secret handling or adding new secret names.

## Facts
- Repository at ~/.hermes/amazon-access-src/amazon-access contains src, tests, scripts, DESIGN.md, README.md, SKILL.md, config.example.toml, and pyproject.toml.
- src/amazon_access/secrets.py implements keychain-backed secret storage with policy that secrets live only in the OS secret store, never in files, env files, logs, or the repo.
- Keychain service constant is SERVICE = "hermes-amazon"; the SecretName enum contains SESSION_COOKIES, SESSION_META, CONFIRM_HMAC_KEY, AUDIT_CHAIN_KEY, and opt-in OTP_TOTP_SEED.
- Exceptions are SecretError (base), SecretNotFound, BackendUnavailable, and UnknownSecret; CommandResult is a frozen dataclass with returncode, stdout, and stderr.
- Runner is an injectable callable so tests avoid shelling out; default_runner uses subprocess.run with a 30-second timeout, capture_output, and text mode.
- Values are opaque strings and callers serialize JSON themselves via set_json and get_json; the module never prints or includes secret values in exceptions.

## Concepts
- keychain secret storage
- SecretName enum closed set
- HMAC confirmation tokens
- audit log chaining
- TOTP MFA opt-in
- subprocess runner abstraction

## Files
- `~/.hermes/amazon-access-src/amazon-access/src/amazon_access/secrets.py`
- `~/.hermes/amazon-access-src/amazon-access/DESIGN.md`

_Importance: 2 · Confidence: 1_
