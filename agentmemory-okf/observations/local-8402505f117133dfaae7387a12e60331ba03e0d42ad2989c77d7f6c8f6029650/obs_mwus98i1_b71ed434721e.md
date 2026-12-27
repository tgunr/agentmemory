---
type: FileRead
title: Read OpenAI/Azure shared transport helpers in agentmemory
description: Read _openai-shared.ts via terminal cat; output truncated
resource: agentmemory://observation/obs_mwus98i1_b71ed434721e
tags: ["OpenAI-compatible providers", "Azure OpenAI URL styles", "legacy vs v1 API versions", "URL auto-detection", "TypeScript transport helpers", "api-version query parameter", "fileread"]
timestamp: 2026-11-24T14:21:30.313417+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 3
confidence: 1
---
# Summary

A terminal cat command read the shared OpenAI/Azure transport helper module in the agentmemory repo. The file centralizes URL construction for legacy Azure deployment-style endpoints and the newer v1 OpenAI-compatible endpoints, with automatic detection from the base URL shape. The tool output was truncated after the v1AzureUrl function definition.

## Facts
- File ~/MCP_Local/agentmemory/src/providers/_openai-shared.ts defines shared transport helpers for OpenAI-compatible LLM and embedding providers.
- DEFAULT_OPENAI_BASE_URL is "https://api.openai.com".
- DEFAULT_AZURE_API_VERSION is "2024-08-01-preview", used only when the base URL contains /openai/deployments/ and OPENAI_API_VERSION is unset.
- Legacy Azure URL pattern is /openai/deployments/<deployment>/chat/completions with a mandatory api-version query param; the deployment name is in the path.
- v1 (GA Apr-2025) Azure pattern is /openai/v1/chat/completions with no api-version query param and no /deployments/ segment; the deployment name is passed in the request body as model.
- Azure style is auto-detected from the URL path, not a flag: if the path matches /\/openai\/deployments\// it is legacy, otherwise v1.
- detectAzure(baseUrl) returns true when the parsed hostname ends with .openai.azure.com, and false on URL parse errors.
- azureStyleOf(baseUrl) returns legacy when the pathname matches /\/openai\/deployments\//, otherwise v1; defaults to v1 on parse errors.
- legacyAzureUrl appends the route to the existing base pathname, strips trailing slashes, and sets api-version via searchParams while preserving pre-existing query params.
- v1AzureUrl routes through /openai/v1/<path>, preserves existing query params such as proxy/diagnostics tokens, and never appends api-version.
- Users opt into v1 by stripping the /openai/deployments/<deployment> suffix from OPENAI_BASE_URL or never adding it.

## Concepts
- OpenAI-compatible providers
- Azure OpenAI URL styles
- legacy vs v1 API versions
- URL auto-detection
- TypeScript transport helpers
- api-version query parameter

## Files
- `~/MCP_Local/agentmemory/src/providers/_openai-shared.ts`

_Importance: 3 · Confidence: 1_
