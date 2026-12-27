---
type: Observation
title: Loaded service-debugging skill for local daemon endpoint failures
description: Guidance for long-running local services that respond but have selective endpoint failures or stale rebuild symptoms.
resource: agentmemory://observation/obs_muurtkv6_12172a39f29f
tags: ["service debugging", "local daemon debugging", "launchd", "systemd", "Node native module ABI", "NODE_MODULE_VERSION", "runtime mismatch", "endpoint failure isolation", "observation"]
timestamp: 2026-10-05T04:49:55.167954+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 4
confidence: 1
---
# Summary

The agent retrieved the service-debugging skill to handle debugging of long-running local daemons with selective endpoint failures. The guidance emphasizes confirming the actual runtime of the running process and using launchd or systemd as the faithful environment before rebuilding or concluding a service is broken.

## Facts
- The loaded skill is service-debugging version 1.0.0 by Hermes Agent, MIT, for linux and macos; tags include debugging, services, daemons, runtime, launchd, systemd, local-server, and endpoint-isolation; related skill is systematic-debugging.
- It covers long-running local services under launchd or systemd that are up but misbehave, such as one endpoint returning 500 or a rebuild not changing symptoms; systematic-debugging is for code root cause, while this skill is for running daemons.
- Key trap: the daemon may run under a different node or python runtime than the interactive shell, so rebuilding with the shell runtime can appear successful but not fix the service.
- Use the worker PID via pgrep for the service entry such as dist/index.mjs, then lsof to find the executable backing open text files and run that binary with -v and process.versions.modules to get the ABI NODE_MODULE_VERSION; compare with the shell node version.
- Rebuild native modules with the worker runtime first by prepending its bin directory to PATH; verify the .node file mtime changes and that requiring the module succeeds under the worker node. A successful rebuild message alone is insufficient.
- Read service stderr for the running ABI, for example a message requiring NODE_MODULE_VERSION 147 when a rebuild targeted 127 means the wrong runtime was used; check launchctl list exit codes for launchd.
- When the agent shell is not the service environment, wrappers may rewrite python -c through runpy or exec and inherited PYTHONPATH, VIRTUAL_ENV, or PATH can repoint sys.executable and sys.prefix; an inconsistent or venv-based probe is untrustworthy.
- Re-measure by having launchd spawn a real script file, not python -c, that prints sys.executable, sys.prefix, sys.path, and relevant imports and json.dumps results to a PROBE_OUT path; copy the service environment variables into the plist EnvironmentVariables such as PATH, HOME, and app-specific variables.
- Use launchd as the faithful harness; env -i from a shell is not equivalent and can drop PATH or cause the shell to try to execute HOME as a command. Do not loop-sleep in a foreground call while waiting for this.
- The tool output was truncated after the Phase 1b launchd ground-truth probe instructions, so later content was not available.

## Concepts
- service debugging
- local daemon debugging
- launchd
- systemd
- Node native module ABI
- NODE_MODULE_VERSION
- runtime mismatch
- endpoint failure isolation
- launchd ground truth probe
- Python runpy/exec wrapper rewrite

_Importance: 4 · Confidence: 1_
