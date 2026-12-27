---
type: Search
title: cli_output module usage across codebase
description: Searched for cli_output references in /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_mugdksg6_098b4f94fed0
tags: ["hermes_cli.cli_output module", "lazy import facade pattern", "Python module migration", "CLI output utilities", "search"]
timestamp: 2026-09-25T03:02:24.004506+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

A content search for "cli_output" revealed that hermes_cli.cli_output is a widely-used utility module providing CLI input/output helpers. Many modules import functions like line_input and prompt directly, while main.py and model_setup_flows.py use a lazy-loading facade pattern. The compat manifest documents this as a moved-lazy migration target, indicating an ongoing module reorganization.

## Facts
- Search found 50 matches for "cli_output" across multiple files
- Most matches are imports from hermes_cli.cli_output (line_input, prompt, prompt_yes_no, print_info, print_success, print_warning, print_error, print_header, print_truncated)
- compat_manifest.json lists hermes_cli.cli_output as a move target (lines 3789, 3903)
- COMPAT_MANIFEST.md documents line_input as moved-lazy to hermes_cli.cli_output (lines 1410, 1454)
- main.py line 3638 and model_setup_flows.py line 1195 use lazy-loading facade tuples ('hermes_cli.cli_output', 'line_input')
- gateway.py imports line_input with noqa F401, noting it is resolved lazily by siblings through the facade
- Adapter files (whatsapp, matrix) also import from hermes_cli.cli_output

## Concepts
- hermes_cli.cli_output module
- lazy import facade pattern
- Python module migration
- CLI output utilities

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_output.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/main.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/model_setup_flows.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/gateway.py`
- `/Users/davec/.hermes/hermes-agent/compat_manifest.json`
- `/Users/davec/.hermes/hermes-agent/COMPAT_MANIFEST.md`
- `/Users/davec/.hermes/hermes-agent/plugins/platforms/whatsapp/adapter.py`
- `/Users/davec/.hermes/hermes-agent/plugins/platforms/matrix/adapter.py`

_Importance: 5 · Confidence: 1_
