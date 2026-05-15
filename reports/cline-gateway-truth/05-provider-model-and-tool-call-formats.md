# 05-provider-model-and-tool-call-formats.md

Commit analyzed: `8bbd1ea0f1f2dc7093316767411de32c5922ca0c`.

## Prompt and Native Tool Specs

- `getSystemPrompt()` returns a rendered system prompt and optional native tools when native calls are enabled. [confirmed-source]
- `ClineToolSet` resolves model-family variants, filters by context requirements, adds dynamic subagent specs, adds MCP dynamic specs for native tools, and converts tool specs using provider-specific converters. [confirmed-source]
- `spec.ts` converts Cline tool specs to OpenAI Chat Completions tools, Anthropic-style input schemas, Gemini function declarations, and OpenAI Responses API tools. [confirmed-source]

## Provider Paths

- Provider implementations exist under `src/core/api/providers/`, including OpenAI, OpenAI-native, Anthropic, Bedrock, Gemini/Vertex, OpenRouter, Ollama, LM Studio, LiteLLM, and many OpenAI-compatible services. [confirmed-source]
- Stream transform files under `src/core/api/transform/` normalize provider outputs into common stream chunks including `tool_calls`. [confirmed-source]
- `ToolCallProcessor` accumulates OpenAI-compatible streamed tool-call `id`, `name`, and `arguments` before yielding normalized tool-call chunks. [confirmed-source]

## Tool-Call Formats

- XML/non-native tools are parsed from assistant text using tool tags generated from `getToolUseNames()`. [confirmed-source]
- Native tool calls are converted into `ToolUse` blocks by `StreamResponseHandler.ToolUseHandler`, which handles partial JSON and maps native MCP names. [confirmed-source]
- Provider differences mean a gateway should preserve both raw provider chunks and normalized Cline `ToolUse` objects. [inferred]

## Local Model Risks

- Local/OpenAI-compatible models may emit malformed JSON, wrong tool names, XML when native tools are expected, or native chunks when non-native mode is active; subagent runner has defensive fallback for structured tool calls in non-native mode. [source-derived]
- Gateway policy should quarantine invalid or unknown names and validate params after normalization, not trust provider schemas alone. [inferred]
