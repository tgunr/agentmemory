---
type: FileRead
title: Memory provider discovery and safe entry-point resolution
description: Inspected memory plugin discovery logic in the Hermes agent memory plugin package.
resource: agentmemory://observation/obs_mtbkbxiy_bf1707e8bf20
tags: ["memory provider discovery", "Python entry points", "import safety", "plugin.yaml metadata", "hermes_cli plugin resolution", "fileread"]
timestamp: 2026-08-27T13:32:54.776549+00:00
source: agentmemory
session_id: 20260827_081823_a583e8
importance: 3
confidence: 1
---
# Summary

The code implements lazy, import-safe discovery of memory providers so dashboard and argument parsing can enumerate options without executing provider code. It distinguishes cheap name listing from full discovery that reads plugin metadata and checks provider availability.

## Facts
- _entry_point_package_dir resolves a provider entry point's package directory without importing it, avoiding execution of third-party code during discovery.
- It extracts the module name from the entry point value before the first colon, calls hermes_cli.plugins.resolve_module_origin, and returns the parent directory only when the resolved origin is __init__.py; otherwise it returns None.
- Resolution failures are logged at debug level and result in None, keeping discovery resilient to malformed or missing entry points.
- find_provider_entry_point(name) searches _iter_entry_points and returns the matching entry point or None.
- list_memory_provider_names() performs a directory scan plus entry-point enumeration without importing providers or running availability checks, making it safe at module import time and for dashboard config schemas such as the memory.provider dropdown.
- discover_memory_providers() returns (name, description, is_available) tuples and prioritizes bundled providers, then user-installed directory providers, then pip entry-point providers on name collisions.
- Directory provider descriptions are read from plugin.yaml using yaml.safe_load with encoding utf-8-sig, and availability is checked by loading the provider and calling is_available().

## Concepts
- memory provider discovery
- Python entry points
- import safety
- plugin.yaml metadata
- hermes_cli plugin resolution

## Files
- `/Users/davec/.hermes/hermes-agent/plugins/memory/__init__.py`

_Importance: 3 · Confidence: 1_
