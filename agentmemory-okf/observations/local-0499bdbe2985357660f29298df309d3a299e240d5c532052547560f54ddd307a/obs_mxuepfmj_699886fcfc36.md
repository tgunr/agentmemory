---
type: CommandRun
title: Read amazon-access project files (README, pyproject, .gitignore, DESIGN.md)
description: Workspace t_f40bd249/amazon-access, task t_9f86a4a2
resource: agentmemory://observation/obs_mxuepfmj_699886fcfc36
tags: ["secret storage / keychain backend", "session management", "Amazon access guardrails", "DESIGN.md", "commandrun"]
timestamp: 2026-12-19T12:41:53.755928+00:00
source: agentmemory
session_id: local-0499bdbe2985357660f29298df309d3a299e240d5c532052547560f54ddd307a
importance: 6
confidence: 1
---
# Summary

Read the project configuration and design documents for the amazon-access skeleton card. The implementation covers secret storage (macOS Keychain and Linux Secret Service backends) and session management with Amazon-domain cookie filtering. The design establishes strict security boundaries: the agent never handles passwords or OTP codes, and purchases require human confirmation tokens. 34 tests pass offline with mocked backends.

## Facts
- Project: amazon-access (skeleton) - Credential, session and purchasing guardrails for Amazon account access
- Task: t_9f86a4a2 (child of t_792c9df4 "Amazon access"), status: design + secret-storage skeleton implemented, 34 tests passing offline
- Files: src/amazon_access/secrets.py (SecretName registry, SecretBackend protocol, MacKeychainBackend, LinuxSecretServiceBackend, KeychainSecretStore), src/amazon_access/session.py (SessionMeta/SessionRecord, SessionStore with save/load/sliding refresh/verification deadline/invalidate, amazon.*-only cookie filtering)
- Design references guardrail IDs GR-01…GR-18 and failure modes FM-01…FM-25
- Approach: browser automation against amazon.com using user's own interactively-established session; adapter-swappable (Playwright → Selenium/CDP)
- Hard rules: agent never sees/stores Amazon password; agent never handles OTP/MFA; no credentials/cookies/OTP seeds written to files/logs/git; purchases deny-by-default unless human-supplied confirmation token present
- pyproject.toml: name=amazon-access, version=0.1.0, requires-python>=3.10, pytest with pythonpath=src and testpaths=tests
- .gitignore excludes *.jsonl, screenshots/, .env*, *.har, cookies*, storage_state*, .amazon-profile/, __pycache__/, *.pyc, .pytest_cache/

## Concepts
- secret storage / keychain backend
- session management
- Amazon access guardrails
- DESIGN.md

## Files
- `~/.hermes/kanban/workspaces/t_f40bd249/amazon-access/README.md`
- `~/.hermes/kanban/workspaces/t_f40bd249/amazon-access/pyproject.toml`
- `~/.hermes/kanban/workspaces/t_f40bd249/amazon-access/.gitignore`
- `~/.hermes/kanban/workspaces/t_f40bd249/amazon-access/DESIGN.md`
- `~/.hermes/kanban/workspaces/t_f40bd249/amazon-access/src/amazon_access/secrets.py`
- `~/.hermes/kanban/workspaces/t_f40bd249/amazon-access/src/amazon_access/session.py`

_Importance: 6 · Confidence: 1_
