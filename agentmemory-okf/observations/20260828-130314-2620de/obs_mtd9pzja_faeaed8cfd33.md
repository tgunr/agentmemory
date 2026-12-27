---
type: Search
title: Search for command arg substitution patterns in .hermes Python files
description: Searched /Users/davec/.hermes for substitute_quick_command_args/get_command_args/$@/$1 in *.py
resource: agentmemory://observation/obs_mtd9pzja_faeaed8cfd33
tags: ["command argument substitution", "hidden files / gitignored search", "search"]
timestamp: 2026-08-28T18:11:27.139183+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 3
confidence: 1
---
# Summary

A grep for command-argument substitution helpers across the .hermes Python tree returned no visible-file hits; all 590 matches came from gitignored/hidden test_xlsx_skill.py files under profile directories, indicating the relevant implementation is likely in a non-Python or excluded location.

## Facts
- 0 matches in visible (non-hidden, non-gitignored) files
- 590 matches in 50 hidden or gitignored files, mostly test_xlsx_skill.py across profiles (personal, systems, shop, develop, ranch, +45 more)
- Pattern searched: substitute_quick_command_args|get_command_args|\$@|\$1

## Concepts
- command argument substitution
- hidden files / gitignored search

## Files
- `/Users/davec/.hermes/profiles/personal/skills/productivity/xlsx/tests/test_xlsx_skill.py`
- `/Users/davec/.hermes/profiles/systems/skills/productivity/xlsx/tests/test_xlsx_skill.py`
- `/Users/davec/.hermes/profiles/shop/skills/productivity/xlsx/tests/test_xlsx_skill.py`
- `/Users/davec/.hermes/profiles/develop/skills/productivity/xlsx/tests/test_xlsx_skill.py`
- `/Users/davec/.hermes/profiles/ranch/skills/productivity/xlsx/tests/test_xlsx_skill.py`

_Importance: 3 · Confidence: 1_
