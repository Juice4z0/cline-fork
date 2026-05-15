# 02-tool-execution-pipeline.md

Commit analyzed: `8bbd1ea0f1f2dc7093316767411de32c5922ca0c`.

## Pipeline

```text
provider chunks
  -> native tool deltas in StreamResponseHandler.ToolUseHandler
  -> XML text in parseAssistantMessageV2
  -> Task.processNativeToolCalls / Task.presentAssistantMessage
  -> ToolExecutor.executeTool
  -> ToolExecutorCoordinator.execute
  -> handler.execute
  -> ToolResultUtils.pushToolResult
  -> taskState.userMessageContent
```

## Key Behaviors

- Native tool calls are streamed as provider `tool_calls`, accumulated by `ToolUseHandler`, converted to Cline `ToolUse`, and can preserve provider tool-use IDs for paired tool results. [confirmed-source]
- XML/non-native tool calls are parsed by `parseAssistantMessageV2`, which builds tool tags from `getToolUseNames()` and params from `toolParamNames`. [confirmed-source]
- `Task.presentAssistantMessage()` gates unsafe tools behind the initial checkpoint promise while allowing `READ_ONLY_TOOLS` to run in parallel. [confirmed-source]
- `ToolExecutor.execute()` returns `false` when no coordinator handler exists, canonicalizes `attempt_completion` legacy `response`, enforces plan-mode restrictions, closes browser for non-browser tools, and separates partial UI handling from complete execution. [confirmed-source]
- `ToolExecutor.handleCompleteBlock()` executes through the coordinator, pushes tool results, runs loop detection, updates last-tool state, runs PostToolUse hooks, and updates focus-chain state. [confirmed-source]
- `ToolResultUtils.pushToolResult()` serializes string results as text or provider-native `tool_result` blocks depending on the available tool-use ID. [confirmed-source]

## External Gateway Intercepts

- Before normalization: capture raw provider tool-call chunks and XML text. [inferred]
- After normalization: capture `ToolUse.name`, params, `call_id`, `isNativeToolCall`, and mapped provider tool-use ID. [inferred]
- Before handler execution: enforce category policy and path/command/MCP/subagent policy. [inferred]
- After handler execution: capture result, side effects, hook decisions, and state changes. [inferred]
