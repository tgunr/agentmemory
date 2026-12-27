---
type: CommandRun
title: Inspected Kilo schema Config keys and model/compaction fields
description: Terminal Python query against /tmp/kilo-schema2.json
resource: agentmemory://observation/obs_mujszvxq_f21e0b25a732
tags: ["JSON schema", "Kilo configuration", "model selection", "compaction", "small_model", "commandrun"]
timestamp: 2026-09-27T12:37:21.130470+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 3
confidence: 1
---
# Summary

A Python script loaded the Kilo JSON schema and printed the top-level definitions plus selected Config properties. The inspection confirmed where model selection, small-model usage, and compaction settings are defined, which is useful for configuring or validating Kilo behavior. The output was truncated while printing the preserve_recent_ compaction property.

## Facts
- /tmp/kilo-schema2.json contains a $defs object with LogLevel, ServerConfig, ConfigV2.Reference.Git, ConfigV2.Reference.Local, PermissionActionConfig, PermissionObjectConfig, PermissionRuleConfig, PermissionConfig, AgentConfig, ProviderConfig, McpLocalConfig, McpOAuthConfig, McpRemoteConfig, LayoutConfig, ImageAttachmentConfig, AttachmentConfig, Policy.Effect, ConfigV2.Experimental.Policy, and Config.
- The Config properties list includes model, small_model, compaction, and hide_prompt_training_models among many others such as shell, logLevel, server, command, skills, references, reference, watcher, snapshot, plugin, share, autoshare, autoupdate, provider, mcp, instructions, layout, permission, tools, attachment, enterprise, tool_output, experimental, retention, and related display/privacy options.
- model is a string in provider/model format and accepts either a reference to models.dev/model-schema.json#/$defs/Model or null; small_model is described as the model for tasks such as title generation and has the same string-or-null schema.
- compaction is an object with auto boolean defaulting to true, prune boolean defaulting to false, tail_turns integer minimum 0 maximum 9007199254740991 for retaining recent user turns verbatim during compaction, and a preserve_recent_ property whose details were truncated by the output.
- hide_prompt_training_models is a boolean that hides Kilo Gateway models which may train on prompts from model listings.

## Concepts
- JSON schema
- Kilo configuration
- model selection
- compaction
- small_model

## Files
- `/tmp/kilo-schema2.json`

_Importance: 3 · Confidence: 1_
