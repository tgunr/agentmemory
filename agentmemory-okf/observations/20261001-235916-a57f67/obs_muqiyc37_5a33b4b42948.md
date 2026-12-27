---
type: Search
title: Found env_var_enabled definition and usage
description: Searched *.py for "def env_var_enabled" in hermes-agent
resource: agentmemory://observation/obs_muqiyc37_5a33b4b42948
tags: ["environment variable checking", "Python function definition", "environment variable", "search"]
timestamp: 2026-10-02T05:30:35.825196+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 4
confidence: 1
---
# Summary

Searched Python files for the env_var_enabled function definition and found it in utils.py, where it checks if an environment variable is set to a truthy value. It is also imported and referenced in hermes_cli/bang_shell.py. The search returned 14 total matches but output was truncated.

## Facts
- Function env_var_enabled defined in /Users/davec/.hermes/hermes-agent/utils.py at line 34
- Signature: def env_var_enabled(name: str, default: str = "") -> bool: returns is_truthy_value(os.getenv(name, default), default=False)
- Imported and used in /Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py at line 49
- Total match count is 14; results were truncated

## Concepts
- environment variable checking
- Python function definition
- environment variable

## Files
- `/Users/davec/.hermes/hermes-agent/utils.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/bang_shell.py`

_Importance: 4 · Confidence: 1_
