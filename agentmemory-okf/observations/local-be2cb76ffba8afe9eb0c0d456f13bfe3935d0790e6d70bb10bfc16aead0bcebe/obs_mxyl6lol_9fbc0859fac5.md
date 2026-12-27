---
type: FileRead
title: Inspected build_subprocess_env env factory in local.py
description: Read of terminal_backends/local.py lines 460-495 covering child process env construction
resource: agentmemory://observation/obs_mxyl6lol_9fbc0859fac5
tags: ["subprocess environment construction", "secret scrubbing and sanitization", "profile home isolation (HERMES_HOME)", "multiplex secret scope", "env sanitization patterns", "fileread"]
timestamp: 2026-12-22T10:54:17.157276+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 6
confidence: 1
---
# Summary

A grep was run to locate and read build_subprocess_env in the Hermes agent's local terminal backend. The result documents the env-construction logic used to isolate secrets and profile homes when spawning child processes. This matters for understanding credential scoping across launch, routed, and served profiles.

## Facts
- build_subprocess_env(base=None, inherit_profile_home=True, scrub_secrets=True, extra=None, strip_launch_profile=False) is the single factory for child-process envs at terminal_backends/local.py:460.
- When scrub_secrets=True it returns _sanitize_subprocess_env(env, extra); scrub_secrets=False preserves secrets needed for git credential flows and bws/op, still applies _apply_profile_home, extra, strip_supervised_process_identity, and delegated_child_subprocess_env.
- inherit_profile_home bridges HERMES_HOME and HOME; extra is applied last so caller overrides win.
- strip_launch_profile calls strip_launch_profile_env to remove LAUNCH profile .env residue (no-op unless a routed home is active), then overlays the multiplex secret scope (routed profile .env and source values never in os.environ) and re-applies managed keys before scrubbing.
- strip_supervised_process_identity drops the supervised process's own identity from the env in both modes.
- The read also exposed served_profile_child_env (starting line 498) for processes acting for a served/routed profile, but output was truncated.

## Concepts
- subprocess environment construction
- secret scrubbing and sanitization
- profile home isolation (HERMES_HOME)
- multiplex secret scope
- env sanitization patterns

## Files
- `/home/davec/.hermes/hermes-agent/terminal_backends/local.py`

_Importance: 6 · Confidence: 1_
