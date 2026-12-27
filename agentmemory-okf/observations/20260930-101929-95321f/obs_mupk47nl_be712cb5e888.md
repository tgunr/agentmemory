---
type: CommandRun
title: MultiboardGapFill test harness crashes on undefined Logger
description: Ran in /tmp/multiboard against /Users/davec/.hermes/skills/gcode-stacked-prints/scripts/MultiboardGapFill.py
resource: agentmemory://observation/obs_mupk47nl_be712cb5e888
tags: ["Cura PostProcessingPlugin script", "Python module stubbing / import mocking", "NameError: undefined global Logger", "G-code gap-fill post-processing", "commandrun"]
timestamp: 2026-10-01T13:15:21.625572+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

The test harness for the MultiboardGapFill Cura post-processing wrapper crashed during Test 1 because execute() calls Logger.log() without importing Logger into module scope. The UM.Logger stub was registered, but the bare name Logger is undefined, so all subsequent tests were skipped. This indicates a missing import in MultiboardGapFill.py that must be fixed before gap-fill insertion can be validated.

## Facts
- Command: python3 heredoc loading MultiboardGapFill.py as a Cura post-processing script with UM and PostProcessingPlugin stubs
- Test 1 (single-chunk round-trip vs input_gapfill.gcode) failed at line 783 in execute()
- Error: NameError: name 'Logger' is not defined at call Logger.log("i", "MultiboardGapFill: %s", line)
- Stubs registered UM.Logger.FakeLogger, but the plugin references the bare global Logger without importing it
- exit_code: 1; Tests 2-5 did not run

## Concepts
- Cura PostProcessingPlugin script
- Python module stubbing / import mocking
- NameError: undefined global Logger
- G-code gap-fill post-processing

## Files
- `/Users/davec/.hermes/skills/gcode-stacked-prints/scripts/MultiboardGapFill.py`
- `/tmp/multiboard/input.gcode`
- `/tmp/multiboard/input_gapfill.gcode`
- `/tmp/multiboard/synth_abs.gcode`

_Importance: 5 · Confidence: 1_
