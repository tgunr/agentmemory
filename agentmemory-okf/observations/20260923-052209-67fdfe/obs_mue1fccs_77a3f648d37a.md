---
type: CommandRun
title: Skill creation rejected: browser-authentication description too long
description: skill_manage create operation aborted due to 137-char description exceeding 60-char system-prompt budget
resource: agentmemory://observation/obs_mue1fccs_77a3f648d37a
tags: ["skill management", "system-prompt budget", "browser authentication", "skill description length limit", "commandrun"]
timestamp: 2026-09-23T11:46:42.121634+00:00
source: agentmemory
session_id: 20260923_052209_67fdfe
importance: 5
confidence: 1
---
# Summary

The skill_manage tool rejected creation of the "browser-authentication" skill because its 137-character description exceeded the 60-character system-prompt budget. The entire batch was rolled back with zero skills completed. The skill body contains detailed authentication procedures including vault handling, SSO flows, and React/SPA form submission, which should be moved out of the description field.

## Facts
- Tool: skill_manage, action: create, category: web, skill name: browser-authentication
- Description was 137 characters: "Log a user into a site via the agent browser. Use when signing in, reading paywalled/member-only pages, or wiring vault/Bitwarden logins."
- System-prompt budget requires 60 chars max: one sentence, trigger first, ends with period
- Skill index truncates descriptions over limit to 57 chars + "...", destroying routing signal
- Fix: Move detail into skill body, keep description under 60 chars
- Batch aborted, all touched skills rolled back, completed_before_failure: 0

## Concepts
- skill management
- system-prompt budget
- browser authentication
- skill description length limit

## Files
- `browser-authentication`

_Importance: 5 · Confidence: 1_
