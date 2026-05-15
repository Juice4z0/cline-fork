# 06-gateway-design-implications.md

Commit analyzed: `8bbd1ea0f1f2dc7093316767411de32c5922ca0c`.

## Deterministic Inputs

- Built-in tool IDs: `src/shared/tools.ts`. [confirmed-source]
- Built-in handler map: `src/core/task/tools/ToolExecutorCoordinator.ts`. [confirmed-source]
- Prompt specs: `src/core/prompts/system-prompt/tools/`, command prompts, and context-management prompts. [confirmed-source]
- Dynamic naming rules: MCP `0mcp0` names and subagent `use_subagent_` names. [confirmed-source]

## Non-Deterministic / Model-Driven Inputs

- Tool selection, params, command risk flag, completion claims, condense summaries, skill activation, subagent behavior, and provider-native formatting are model-driven. [source-derived]
- MCP server behavior, command side effects, browser state, and network results are external. [source-derived]

## Recommended Initial Policy

1. Observe only; log normalized and raw tool calls. [inferred]
2. Quarantine unknown names, dynamic MCP names, and dynamic subagent names until inventoried. [inferred]
3. Treat `READ_ONLY_TOOLS` as a Cline scheduling hint, not a gateway safety label; browser/web/subagents require external-risk classification. [confirmed-source]
4. Require approval for write, execute, MCP, browser/web, subagent, context compaction, completion, and report_bug. [inferred]
5. Require drift checks on source-of-truth files before each Cline upgrade. [inferred]

## Minimum Runtime Validation Matrix

| Scenario | Why | Confidence |
|---|---|---|
| XML tool call for every built-in tool | Verify parser + handler behavior. | [unknown] |
| Native tool call for OpenAI/Anthropic/Gemini-like providers | Verify ID/result pairing and schemas. | [unknown] |
| MCP native dynamic tool call | Verify `0mcp0` transformation and approval. | [unknown] |
| Dynamic subagent tool call | Verify `use_subagent_` prompt and handler fallback. | [unknown] |
| Rejected write/command/MCP/subagent | Verify taskState and userMessageContent behavior. | [unknown] |
| Strict plan mode mutation attempt | Verify blocking and result shape. | [unknown] |
| Condense/summarize with hooks | Verify context snapshot and cancellation. | [unknown] |
| Checkpoint/rollback around write tools | Verify auditable file-state recovery. | [unknown] |
