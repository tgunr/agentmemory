---
type: discovery
title: Viewed amazon-access skill definition
description: Read-only Amazon order lookup and confirmed-order placement skill
resource: agentmemory://observation/obs_my1e8vhv_56017f3cb06f
tags: ["browser automation", "Amazon orders", "guardrails", "human-in-the-loop confirmation", "secret hygiene", "discovery"]
timestamp: 2026-12-24T10:03:24.403837+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 3
confidence: 1
---
# Summary

Viewed the amazon-access skill, which provides read-only Amazon order history lookup and guarded order placement. The skill enforces a preview-confirm-place flow requiring a human-minted token, and includes session lifecycle and audit commands. It is read-only safe except for place, which always needs human confirmation.

## Facts
- Skill located at /home/davec/.hermes/skills/integrations/amazon-access/SKILL.md
- Read-only commands (orders list/details) are safe to run freely; place is the only writing command and requires a human-minted token
- preview is a dry run that prints a summary plus hash; confirm mints a single-use token; place refuses on any mismatch
- Session lifecycle commands: login, logout, revoke, panic
- Exit code 8 (unknown order state) means do not retry; reconcile order history first
- Captcha/OTP/sign-in walls require stopping and asking the human; never solve or bypass
- Prerequisites: uv pip install -e 'scripts/amazon-access[browser,test]', playwright install chromium, stored session, config at ~/.hermes/amazon-access/config.toml
- Linked files: references/README.md, references/DESIGN.md, scripts/offline_demo.py
- Related skills: browser-authentication, web-scraping, secret-hygiene

## Concepts
- browser automation
- Amazon orders
- guardrails
- human-in-the-loop confirmation
- secret hygiene

## Files
- `integrations/amazon-access/SKILL.md`
- `/home/davec/.hermes/skills/integrations/amazon-access/references/README.md`
- `/home/davec/.hermes/skills/integrations/amazon-access/references/DESIGN.md`
- `/home/davec/.hermes/skills/integrations/amazon-access/scripts/offline_demo.py`

_Importance: 3 · Confidence: 1_
