---
type: CommandRun
title: Grep found 10 test files matching skill/route patterns in hermes-webui
description: Searched Python files for skill+route, slash+route, quick_command+route references
resource: agentmemory://observation/obs_mrxdd7ro_03fe473d2c85
tags: ["grep", "skill route", "test files", "hermes-webui", "commandrun"]
timestamp: 2026-07-23T10:29:28.588152+00:00
source: agentmemory
session_id: 20260722_161423_6e28d6
importance: 2
confidence: 1
---
# Summary

A recursive grep search was run across the hermes-webui Python codebase to find test files referencing skill-related routing patterns (skill+route, slash+route, quick_command+route). The search returned 10 test files covering external skill categories, skill disabled state, save symlink guard, skill usage, skills toggle, profile-scoped skills, provider mismatch, sprint47, profile provider resolution, and commands endpoint—all excluding __pycache__.

## Facts
- Command: grep -rln "skill.*route\|route.*skill\|slash.*route\|quick_command.*route" /Users/davec/hermes-webui --include="*.py" 2>/dev/null | grep -v __pycache__ | head -10
- Found 10 matching test files under /Users/davec/hermes-webui/tests/
- Matching files include test_issue4053_external_skill_categories.py, test_issue3066_profile_skill_disabled_state.py, test_skill_save_symlink_guard.py, test_skill_usage.py, test_skills_toggle.py
- Additional files: test_issue1880_profile_scoped_skills.py, test_provider_mismatch.py, test_sprint47.py, test_issue3405_profile_provider_resolution.py, test_commands_endpoint.py
- __pycache__ directories were excluded from results; exit code 0

## Concepts
- grep
- skill route
- test files
- hermes-webui

## Files
- `/Users/davec/hermes-webui/tests/test_issue4053_external_skill_categories.py`
- `/Users/davec/hermes-webui/tests/test_issue3066_profile_skill_disabled_state.py`
- `/Users/davec/hermes-webui/tests/test_skill_save_symlink_guard.py`
- `/Users/davec/hermes-webui/tests/test_skill_usage.py`
- `/Users/davec/hermes-webui/tests/test_skills_toggle.py`
- `/Users/davec/hermes-webui/tests/test_issue1880_profile_scoped_skills.py`
- `/Users/davec/hermes-webui/tests/test_provider_mismatch.py`
- `/Users/davec/hermes-webui/tests/test_sprint47.py`
- `/Users/davec/hermes-webui/tests/test_issue3405_profile_provider_resolution.py`
- `/Users/davec/hermes-webui/tests/test_commands_endpoint.py`

_Importance: 2 · Confidence: 1_
