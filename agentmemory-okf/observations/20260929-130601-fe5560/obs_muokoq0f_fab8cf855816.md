---
type: CommandRun
title: Checked __HERMES_TEST_PYTHON shell variable via activation script
description: Ran python subprocess sourcing scripts/_activation.sh in hermes-agent repo
resource: agentmemory://observation/obs_muokoq0f_fab8cf855816
tags: ["shell environment activation", "environment variable inspection", "pytest debug test execution", "hermes-agent", "commandrun"]
timestamp: 2026-09-30T20:43:34.188961+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

An agent ran a Python subprocess to activate the hermes-agent environment and inspect the __HERMES_TEST_PYTHON variable. The variable came back empty, so the test Python path was not discovered through this activation route. This matters because the agent was trying to find the correct interpreter to run appended debug tests via pytest.

## Facts
- Executed code at /Users/davec/.hermes/hermes-agent to source scripts/_activation.sh and echo $__HERMES_TEST_PYTHON
- Command exit code was 0
- Output was "PY=\n \n", indicating __HERMES_TEST_PYTHON is empty or unset after activation
- Goal was to locate the test Python interpreter for running debug tests through pytest

## Concepts
- shell environment activation
- environment variable inspection
- pytest debug test execution
- hermes-agent

## Files
- `/Users/davec/.hermes/hermes-agent`
- `/Users/davec/.hermes/hermes-agent/scripts/_activation.sh`

_Importance: 3 · Confidence: 1_
