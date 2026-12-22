---
type: Search
title: Search found sys.path.insert/runpy.run_path usage across 20 files
description: hermes-agent codebase pattern match for runtime path manipulation
resource: agentmemory://observation/obs_muur56yk_a6bec6e48ea0
tags: ["sys.path.insert path manipulation", "runpy.run_path script execution", "Python dynamic module loading", "search"]
timestamp: 2026-10-05T04:30:57.401331+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

A code search across the hermes-agent repository identified 20 files using either sys.path.insert to add the hermes-agent path or runpy.run_path to execute Python scripts. This indicates a widespread pattern of dynamic module loading and path manipulation used in tests, CLI tooling, cron scheduling, and the Electron desktop updater. The results help map where runtime path injection occurs, which is relevant for understanding how the agent loads modules and executes scripts in different contexts.

## Facts
- Search query: "sys.path.insert.*hermes-agent|runpy.run_path" in /Users/davec/.hermes/hermes-agent
- Total matching files: 20
- Matches span tests, cron, hermes_cli, scripts, evals, pm, install, apps/desktop/electron directories
- Key files include tests/cron/test_cron_script.py, cron/scheduler_script.py, pm/runtime.py, hermes_cli/venv_sync.py, tests/hermes_bootstrap.py

## Concepts
- sys.path.insert path manipulation
- runpy.run_path script execution
- Python dynamic module loading

## Files
- `/Users/davec/.hermes/hermes-agent/tests/cron/test_cron_script.py`
- `/Users/davec/.hermes/hermes-agent/cron/scheduler_script.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/plugin_worker_support.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_launcher.py`
- `/Users/davec/.hermes/hermes-agent/scripts/bundles/desktop_toolchain.py`
- `/Users/davec/.hermes/hermes-agent/tests-js/update-ui.test.mjs`
- `/Users/davec/.hermes/hermes-agent/evals/key_cmd_picker_live.py`
- `/Users/davec/.hermes/hermes-agent/pm/runtime.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_old_updater_takeover.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_update_completion_process.py`
- `/Users/davec/.hermes/hermes-agent/tests/install/e2e-assets/launch-capture/pm-launch.py`
- `/Users/davec/.hermes/hermes-agent/tests/install/e2e-assets/source-branch-probe.cjs`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/fixtures/source-backend.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_backup_preflight.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/venv_sync.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_update_finish.py`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/updater/checkout-source.test.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/electron/updater/checkout-source.ts`
- `/Users/davec/.hermes/hermes-agent/tests/test_hermes_bootstrap.py`
- `/Users/davec/.hermes/hermes-agent/tests/ci/test_commit_build_staging.py`

_Importance: 5 · Confidence: 1_
