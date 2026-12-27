---
type: Error
title: Python 3.9 lacks StrEnum import from enum module
description: hermes-agent contract generation fails on Python 3.9
resource: agentmemory://observation/obs_mu9ih91w_2aea992c4ceb
tags: ["Python version compatibility", "StrEnum", "enum module", "error"]
timestamp: 2026-09-20T07:45:13.744792+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 6
confidence: 1
---
# Summary

Running gen_gateway_contracts.py failed because base.py imports StrEnum from the enum module, which does not exist in Python 3.9. StrEnum was introduced in Python 3.11, creating a version compatibility issue that blocks contract generation in the hermes-agent project.

## Facts
- Python 3.9 is installed at /Applications/Xcode.app/Contents/Developer/Library/Frameworks/Python3.framework/Versions/3.9/lib/python3.9
- StrEnum was added to the enum module in Python 3.11, not available in Python 3.9
- ImportError occurs in tui_gateway/contracts/base.py line 24: from enum import StrEnum
- Triggered by tui_gateway/contracts/billing_delegation_pets.py line 13 importing from .base
- Working directory: /Users/davec/.hermes/hermes-agent
- Command exit code was 0 despite the Python script failing

## Concepts
- Python version compatibility
- StrEnum
- enum module

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/base.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/billing_delegation_pets.py`
- `/Users/davec/.hermes/hermes-agent/scripts/gen_gateway_contracts.py`

_Importance: 6 · Confidence: 1_
