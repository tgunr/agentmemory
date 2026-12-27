---
type: CommandRun
title: opportunity_scanner run failed due to missing PyYAML; tests show failures
description: process_manage wait on proc_eb0d92232345, task 1d1e6b0e-189c-44e8-abfb-9ef02c38bf0a
resource: agentmemory://observation/obs_mxw3rqth_23190093bd5c
tags: ["process_manage wait command execution", "missing Python dependency PyYAML", "unittest test discovery and failure summary", "opportunity_scanner config validation", "commandrun"]
timestamp: 2026-12-20T17:11:18.149792+00:00
source: agentmemory
session_id: local-f515907c2521c524b605dae0a877cb465d625d7815e2c29ca9b5a7a2a0376a0c
importance: 5
confidence: 1
---
# Summary

A shell sequence was executed via process_manage to validate the opportunity_scanner tool. It failed immediately because PyYAML is not installed, so config.yaml could not be loaded and no report was produced. Downstream report-parsing steps errored with IndexError. The unit test suite then ran, reporting 232 tests with 2 failures, 7 errors, and 8 skipped.

## Facts
- Command ran in /home/davec/.hermes/cache/scratch/js-verify with output dir out-1797786663
- python3 -m opportunity_scanner config.yaml failed: PyYAML is required to read YAML configs; exit_code 2
- No reports/latest.json was generated, causing IndexError in both post-run summary scripts
- Rerun also exited with code 2 (RERUN_EXIT 2)
- unittest discover -s tests: Ran 232 tests in 11.967s, FAILED with 2 failures, 7 errors, 8 skipped
- Wait timeout of 600s was clamped to configured limit of 180s; total duration 8935ms
- process_manage status ok, is_error false despite inner command failures

## Concepts
- process_manage wait command execution
- missing Python dependency PyYAML
- unittest test discovery and failure summary
- opportunity_scanner config validation

## Files
- `/home/davec/.hermes/cache/scratch/js-verify/config.yaml`
- `/home/davec/.hermes/cache/scratch/js-verify/out-1797786663/reports/latest.json`
- `/home/davec/.hermes/cache/scratch/js-verify/run2.log`
- `/home/davec/.hermes/cache/scratch/js-verify/run3.log`
- `/home/davec/.hermes/cache/scratch/js-verify/tests`

_Importance: 5 · Confidence: 1_
