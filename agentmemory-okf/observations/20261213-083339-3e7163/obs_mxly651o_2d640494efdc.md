---
type: FileRead
title: Read gateway_runtime.py lines 30-120: GatewayEndpoint, GatewayDiscovery, attachable
description: Partial read of Hermes agent gateway runtime discovery module, lines 30-120 (offset 30, limit 120)
resource: agentmemory://observation/obs_mxly651o_2d640494efdc
tags: ["Python dataclasses", "gateway discovery", "control socket / control home", "code_sha stale gateway detection", "overlay home and gateway.lock symlink resolution", "drain/restart wait states", "Hermes agent CLI architecture", "fileread"]
timestamp: 2026-12-13T14:36:50.316779+00:00
source: agentmemory
session_id: 20261213_083339_3e7163
importance: 6
confidence: 1
---
# Summary

A partial read of the Hermes gateway runtime module revealed the discovery data model: endpoint ownership metadata (supervisor, capabilities, control_home, code_sha) and a GatewayDiscovery verdict plus attachable() policy that permits clients to attach to ready or restart-wait draining owners. This matters because it defines how clients detect stale gateways after updates and safely re-attach to the correct profile/owner.

## Facts
- File: /Users/davec/.hermes/hermes-agent/hermes_cli/gateway_runtime.py
- Lines 30-38 define GatewayEndpoint dataclass with supervisor (Literal["none","systemd","launchd","windows","external"]), capabilities frozenset[str], control_home (str | None = None) — the home whose control socket answers for this endpoint (profile's own home or default multiplexer's root), and code_sha (str | None = None) — the owner's identify code_sha, used to detect gateways that outlived `hermes update` so attaching clients can restart the owner instead of re-attaching it.
- Lines 41-50 define frozen dataclass GatewayDiscovery with state, endpoint (GatewayEndpoint | None), reason_code (str | None), and detail (str | None) — human-readable cause for a bounded reason_code, including multiplexer park reason, runtime_exited redacted output tail, or unsafe local control node path/owner uid/mode plus the fix; never raw peer data.
- Lines 53-62: attachable(result) returns True only if result.endpoint is not None and (state == "ready" or state == "draining" with reason_code == RESTART_WAIT_REASON from gateway.drain_control). Comment explains draining/restart_wait owners still own their turns and must stay reachable to answer a parked approval/clarify (#139041); shared by every client bootstrap (connect_gateway and Ink's gateway_bootstrap.py).
- Lines 65-74: _canonical_home normalizes via os.path.normcase(str(Path(home).expanduser().resolve())); gateway_profile_home(home) returns the profile home serving home (itself or profile named by a private overlay's gateway.lock) via _overlay_owner_home, using profile_id comparison rather than overlay path, and is not normcased since profile_id keeps owner spelling (Windows).
- Lines 77-91: _overlay_owner_home handles Windows by returning home; otherwise imports DiscoveryError, _private_lock, _private_node from hermes_cli.gateway_runtime_discovery, validates home via _private_node(home, kind="directory", home=True), resolves the gateway.lock symlink strictly, requires it to be a symlink whose target name is "gateway.lock" in a valid parent directory before treating the target as owner home.
- Output was truncated after line ~91 of the returned range.

## Concepts
- Python dataclasses
- gateway discovery
- control socket / control home
- code_sha stale gateway detection
- overlay home and gateway.lock symlink resolution
- drain/restart wait states
- Hermes agent CLI architecture

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/gateway_runtime.py`

_Importance: 6 · Confidence: 1_
