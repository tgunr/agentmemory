---
type: CommandRun
title: Hermes exact-gate venv verification results across 3 environments
description: launchd bootstrapped /tmp/local.hermes.verify.exactgate.plist and printed dependency matrix; result JSON written after ~16s
resource: agentmemory://observation/obs_muuv7iu5_c2125eff1615
tags: ["Python virtualenv testing", "launchd bootstrap / launchctl gui domain", "PyYAML missing dependency", "run_agent module import failure", "agentdir vs repo-cwd execution modes", "commandrun"]
timestamp: 2026-10-05T06:24:44.568736+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 7
confidence: 1
---
# Summary

An exact-gate verification harness was launched through launchd to test whether the Hermes agent and PyYAML import correctly from each Python virtualenv under different working-directory/agentdir configurations. Results show PyYAML is missing everywhere and run_agent is missing from the webuivenv311 agentdir/no-agentdir paths, pointing to environment or packaging gaps rather than code failures. This matters because those import failures would break agent startup in affected environments.

## Facts
- Verification command removed /tmp/hermes-exact-gate-result.json, /tmp/hermes-exact-gate.out.log, /tmp/hermes-exact-gate.err.log, then bootstrapped /tmp/local.hermes.verify.exactgate.plist via launchctl bootstrap gui/$(id -u); result JSON appeared after ~16s (40x2s polling loop).
- Three venvs tested: /Users/davec/.venv (venv313), /Users/davec/.hermes/hermes-agent/venv (agentvenv311), /Users/davec/hermes-webui/.venv (webuivenv311); each run in modes with-agentdir, no-agentdir, repo-cwd.
- Most runs used exe=/Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3 ver=3.14.7; webuivenv311 no-agentdir used /Users/davec/hermes-webui/.venv/bin/python3 ver=3.11.11.
- yaml=FAIL in all 9 combinations with ModuleNotFoundError: No module named 'yaml'.
- agent=OK (class run_agent.AIAgent) in 8 combinations; webuivenv311 with-agentdir and no-agentdir gave agent=FAIL with ModuleNotFoundError: No module named 'run_agent'.
- stderr log was empty and overall exit code was 0; /tmp/hermes-exact-gate-result.json was written.
- Command required approval from a security scan (HIGH: nested executable body unresolved, nested command analysis incomplete; CRITICAL: mass file deletion in root path within 20s) and was approved by the user.

## Concepts
- Python virtualenv testing
- launchd bootstrap / launchctl gui domain
- PyYAML missing dependency
- run_agent module import failure
- agentdir vs repo-cwd execution modes

## Files
- `/tmp/hermes-exact-gate-result.json`
- `/tmp/hermes-exact-gate.out.log`
- `/tmp/hermes-exact-gate.err.log`
- `/tmp/local.hermes.verify.exactgate.plist`

_Importance: 7 · Confidence: 1_
