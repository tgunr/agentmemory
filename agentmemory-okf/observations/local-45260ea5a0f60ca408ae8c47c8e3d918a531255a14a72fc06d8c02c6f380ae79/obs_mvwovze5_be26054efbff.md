---
type: file_write
title: Wrote gateway method-unavailable triage reference and patched skill
description: skill_manage on hermes-gateway-control added references/rpc-method-unavailable-triage.md plus two patches
resource: agentmemory://observation/obs_mvwovze5_be26054efbff
tags: ["JSON-RPC -32601", "Hermes gateway method availability", "canonical vs local methods", "gateway method probing", "PYTHONPATH and interpreter isolation", "skill authoring lint", "file_write"]
timestamp: 2026-10-31T17:43:03.144896+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 5
confidence: 1
---
# Summary

The agent created a triage reference for Hermes gateway JSON-RPC method unavailability and applied two patches to the hermes-gateway-control skill. The reference explains how to distinguish local gateway routes from canonical gateway routes and how to probe a running gateway correctly. Advisory lint warnings note the skill description is clipped and SKILL.md is oversized, suggesting moving depth into references.

## Facts
- skill_manage reported success with 3 operations applied: one write_file and two patch operations on skill hermes-gateway-control.
- The new reference documents JSON-RPC -32601 / unknown method triage for a Hermes backend, noting the wire text is "unknown method: <method> — not available on this Hermes backend" from tui_gateway/contracts/registry.py::unknown_method_message.
- It distinguishes METHODS (+ server._methods) served by tui_gateway.server and tui_gateway/rpc_dispatch.py from CANONICAL_METHODS in contracts/canonical*.py (hermes-gateway-v1) served by gateway/session_controls.py::AuthorityConnection.
- Workspace re-homing is behind session.mutate with operation "workspace" and payload {cwd}, requiring request_id, expected_revision, and expected_generation per contracts/canonical.py::SessionMutateParams; verbs like session.cwd.set and session.workspace.move are local-only.
- The reference includes scripts/probe_gateway_methods.py usage, reading the live gateway's PYTHONPATH via ps eww and importing that checkout's tui_gateway.server to print handler/contract/canonical membership per method.
- Pitfalls recorded: runtime deps come from PYTHONPATH not the interpreter; the gateway runs with -I which ignores PYTHONPATH so re-probing must drop -I; ~/.hermes/gateway.sock is a control socket not JSON-RPC; -32601 is not logged in logs; and formatted errors cannot drive capability fallbacks because rpcErrorMessage runs describeRpcError first.
- Lint warnings: the description is 118 chars and clips to 60 in the skill index, and the SKILL.md body is 24,515 chars (~6,128 tokens), so topic depth should move to references files linked from the body.

## Concepts
- JSON-RPC -32601
- Hermes gateway method availability
- canonical vs local methods
- gateway method probing
- PYTHONPATH and interpreter isolation
- skill authoring lint

## Files
- `references/rpc-method-unavailable-triage.md`

_Importance: 5 · Confidence: 1_
