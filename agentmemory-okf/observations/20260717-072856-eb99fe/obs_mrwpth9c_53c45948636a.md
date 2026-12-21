---
type: FileRead
title: Read MCP server entry point for ollama-router
description: FastMCP server defining two routing tools: recommendation and route-and-generate
resource: agentmemory://observation/obs_mrwpth9c_53c45948636a
tags: ["MCP server", "FastMCP", "Ollama model routing", "LLM model selection", "httpx POST", "dotenv configuration", "tool registration", "fileread"]
timestamp: 2026-07-22T23:30:16.605496+00:00
source: agentmemory
session_id: 20260717_072856_eb99fe
importance: 4
confidence: 1
---
# Summary

Read the FastMCP server entry point for the mcp-ollama-router project. It exposes two MCP tools: one returns a recommended Ollama model/route/memory estimate, and the other routes the prompt, generates via the Ollama /api/generate HTTP endpoint, and returns the response with the model and route used. Config and embedding router are initialized once at module level; OLLAMA_HOST env var overrides the config host.

## Facts
- File is 76 lines (2308 bytes), imports os, httpx, logging, dotenv, FastMCP from mcp.server.fastmcp, and load_config, build_embedding_router, get_recommended_model from .router
- Module-level init: config = load_config(); ollama_host read from OLLAMA_HOST env var, falling back to config["ollama"]["host"], then "http://localhost:11434"; router = build_embedding_router(config)
- FastMCP instance is named "ollama-model-router"
- Tool get_recommended_ollama_model(prompt: str) -> dict delegates to get_recommended_model(prompt, config, router, ollama_host), returning {"error": str(e), "success": False} on exception
- Tool route_and_generate(prompt: str) -> dict calls get_recommended_model, then POSTs to {ollama_host}/api/generate with {model, prompt, stream: False}; timeout from config["ollama"]["timeout"] default 300.0
- route_and_generate returns {model_used, route, response, success: True}; logs a warning if recommendation contains "warning"; raises via response.raise_for_status()
- main() calls mcp.run(); entry guarded by if __name__ == "__main__"

## Concepts
- MCP server
- FastMCP
- Ollama model routing
- LLM model selection
- httpx POST
- dotenv configuration
- tool registration

## Files
- `/Volumes/AI/Servers/MCP/mcp-ollama-router/src/ollama_router/server.py`

_Importance: 4 · Confidence: 1_
