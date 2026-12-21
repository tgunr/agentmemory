---
type: CommandRun
title: Read amazon-access project files via terminal
description: Concatenated README.md, DESIGN.md, source, and test files in workspace t_9f86a4a2
resource: agentmemory://observation/obs_mxuecttl_149e9d78b355
tags: ["Amazon access credential management", "OS secret store integration (Keychain, secret-tool)", "Session store with sliding refresh and cookie filtering", "Deny-by-default purchasing guardrails", "gestão de credenciais Amazon", "commandrun"]
timestamp: 2026-12-19T12:32:05.625009+00:00
source: agentmemory
session_id: local-8e515e798b966dfb409efc00c88a1d094f575fbd671a2d00cdc3f55d0d059a1e
importance: 5
confidence: 1
---
# Summary

A terminal command concatenated and displayed the core files of the amazon-access project, revealing its design contract. The project implements credential, session, and purchasing guardrails for Amazon account access with a browser-automation approach where the human logs in interactively and the agent only detects signed-in state. Secrets live exclusively in the OS secret store (Keychain on macOS, secret-tool on Linux), and purchases are deny-by-default requiring a human confirmation token.

## Facts
- Project: amazon-access (skeleton), located at /home/davec/.hermes/kanban/workspaces/t_9f86a4a2/amazon-access
- Task t_9f86a4a2 is child of t_792c9df4 "Amazon access"; status: design + secret-storage skeleton implemented, 34 tests passing offline
- Architecture: browser automation against amazon.com using user's own interactively-established session; adapter-swappable (Playwright/Selenium/CDP)
- Hard rules: agent never sees/stores Amazon password; never receives OTP; MFA completed by human in browser; no credentials/cookies/OTP seeds written to files, env, logs, git, or process config; only durable home is OS secret store
- Secret backends: SecretName registry, SecretBackend protocol, MacKeychainBackend (/usr/bin/security), LinuxSecretServiceBackend (secret-tool), KeychainSecretStore with get/set/delete/delete_all and JSON helpers
- Session layer: SessionMeta/SessionRecord and SessionStore with save, load, sliding refresh, verification deadline, invalidate, and amazon.*-only cookie filtering
- Purchases are deny-by-default: dry run unless human-supplied summary-bound confirmation token present
- Files read: README.md, DESIGN.md, pyproject.toml, src/amazon_access/__init__.py, src/amazon_access/session.py, src/amazon_access/secrets.py, tests/test_session.py, tests/test_secrets.py

## Concepts
- Amazon access credential management
- OS secret store integration (Keychain, secret-tool)
- Session store with sliding refresh and cookie filtering
- Deny-by-default purchasing guardrails
- gestão de credenciais Amazon

## Files
- `/home/davec/.hermes/kanban/workspaces/t_9f86a4a2/amazon-access/README.md`
- `/home/davec/.hermes/kanban/workspaces/t_9f86a4a2/amazon-access/DESIGN.md`
- `/home/davec/.hermes/kanban/workspaces/t_9f86a4a2/amazon-access/pyproject.toml`
- `/home/davec/.hermes/kanban/workspaces/t_9f86a4a2/amazon-access/src/amazon_access/__init__.py`
- `/home/davec/.hermes/kanban/workspaces/t_9f86a4a2/amazon-access/src/amazon_access/session.py`
- `/home/davec/.hermes/kanban/workspaces/t_9f86a4a2/amazon-access/src/amazon_access/secrets.py`
- `/home/davec/.hermes/kanban/workspaces/t_9f86a4a2/amazon-access/tests/test_session.py`
- `/home/davec/.hermes/kanban/workspaces/t_9f86a4a2/amazon-access/tests/test_secrets.py`

_Importance: 5 · Confidence: 1_
