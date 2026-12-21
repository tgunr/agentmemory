---
type: FileRead
title: Read tui_gateway/methods_profiles.py header
description: First 60 lines of the WebSocket profile JSON-RPC handler module in the Hermes agent repo
resource: agentmemory://observation/obs_mvuh82ku_f0a9d9571847
tags: ["JSON-RPC handlers", "WebSocket gateway", "profile management", "magic byte sniffing", "lazy imports", "fileread"]
timestamp: 2026-10-30T04:32:57.865443+00:00
source: agentmemory
session_id: 20261029_231630_f90a63
importance: 2
confidence: 1
---
# Summary

The agent inspected the top of the WebSocket profile handler module to understand how profile methods are registered and how their bodies reach server.py globals. This matters for adding or debugging JSON-RPC profile endpoints without breaking the module's global-name collision constraints or lazy imports.

## Facts
- Module is tui_gateway/methods_profiles.py, described as the WebSocket twin of the dashboard's /api/profiles API, serving desktop plugins that only have the ws door, built on hermes_cli.profiles primitives.
- Handler bodies are rebound onto server.py globals via method_ctx.bind_module, so they use globals bare; module-level names are published onto server.py and must not collide with its globals.
- _ASSET_EXTS maps png/jpg/webp to image/png, image/jpeg, image/webp; iteration order is the on-disk lookup order for assets.
- _ASSET_MAGIC holds magic byte ranges (png bytes 0-8, jpg 0-3, webp 0-4 plus 8-12) because format is sniffed and the declared mime is never trusted.
- _profile_handler(name, code) decorates a handler so an uncaught exception becomes _err(rid, code, str(e)).
- _lazy(module, name) does a late-bound getattr via __import__ with fromlist, intentionally using the __import__ builtin because rebound bodies only see server.py globals, not this module's imports.
- _pin_profile_model(profile_dir, provider, model, base_url="") calls hermes_cli.web_routers.profiles._write_profile_model lazily.
- _model_provider_params(params) returns stripped (model, provider) strings from params.
- _try(fn, default) and _best_effort(fn) provide exception-safe fallback so best-effort sections never fail each other.

## Concepts
- JSON-RPC handlers
- WebSocket gateway
- profile management
- magic byte sniffing
- lazy imports

## Files
- `~/.hermes/hermes-agent/tui_gateway/methods_profiles.py`

_Importance: 2 · Confidence: 1_
