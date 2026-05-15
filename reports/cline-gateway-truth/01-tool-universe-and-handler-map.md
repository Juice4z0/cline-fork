# 01-tool-universe-and-handler-map.md

Commit analyzed: `8bbd1ea0f1f2dc7093316767411de32c5922ca0c`.

## Findings

- Canonical built-in tool IDs live in `src/shared/tools.ts` as `ClineDefaultTool`; `toolUseNames` is generated from `Object.values(ClineDefaultTool)`. [confirmed-source]
- `getToolUseNames()` returns built-ins plus dynamic names registered by namespace. [confirmed-source]
- `ToolExecutor.registerToolHandlers()` iterates `toolUseNames`, so static handler registration starts from the enum-derived array. [confirmed-source]
- `ToolExecutorCoordinator.toolHandlersMap` maps enum values to handler instances; `focus_chain` intentionally maps to `undefined` in the inspected code. [confirmed-source]
- Dynamic MCP names containing `0mcp0` are normalized to `use_mcp_tool`; dynamic subagent names are accepted when `AgentConfigLoader.isDynamicSubagentTool()` returns true. [confirmed-source]

## Built-in Tool IDs

```text
ask_followup_question
attempt_completion
execute_command
replace_in_file
read_file
write_to_file
search_files
list_files
list_code_definition_names
browser_action
use_mcp_tool
access_mcp_resource
load_mcp_documentation
new_task
plan_mode_respond
act_mode_respond
focus_chain
web_fetch
web_search
condense
summarize_task
report_bug
new_rule
apply_patch
generate_explanation
use_skill
use_subagents
```

## Handler Map Summary

| Tool ID | Handler | Notes | Confidence |
|---|---|---|---|
| ask_followup_question | `AskFollowupQuestionToolHandler` | User follow-up UI; YOLO path returns instruction. | [confirmed-source] |
| attempt_completion | `AttemptCompletionHandler` | Completion UI; optional command. | [confirmed-source] |
| execute_command | `ExecuteCommandToolHandler` | Command execution with permission/approval. | [confirmed-source] |
| replace_in_file | `SharedToolHandler` -> `WriteToFileToolHandler` | Shared write/diff handler. | [confirmed-source] |
| read_file | `ReadFileToolHandler` | Path read, line ranges, cache/UI. | [confirmed-source] |
| write_to_file | `WriteToFileToolHandler` | Full-file write. | [confirmed-source] |
| search_files | `SearchFilesToolHandler` | Regex file search. | [confirmed-source] |
| list_files | `ListFilesToolHandler` | Directory listing. | [confirmed-source] |
| list_code_definition_names | `ListCodeDefinitionNamesToolHandler` | Tree-sitter definitions. | [confirmed-source] |
| browser_action | `BrowserToolHandler` | Browser session control. | [confirmed-source] |
| use_mcp_tool | `UseMcpToolHandler` | MCP tool call. | [confirmed-source] |
| access_mcp_resource | `AccessMcpResourceHandler` | MCP resource read. | [confirmed-source] |
| load_mcp_documentation | `LoadMcpDocumentationHandler` | MCP docs. | [confirmed-source] |
| new_task | `NewTaskHandler` | New task/control. | [confirmed-source] |
| plan_mode_respond | `PlanModeRespondHandler` | Plan-mode response. | [confirmed-source] |
| act_mode_respond | `ActModeRespondHandler` | Act-mode response. | [confirmed-source] |
| focus_chain | none | Map factory returns `undefined`. | [confirmed-source] |
| web_fetch | `WebFetchToolHandler` | Network fetch. | [confirmed-source] |
| web_search | `WebSearchToolHandler` | Network search. | [confirmed-source] |
| condense | `CondenseHandler` | Context truncation after user acceptance. | [confirmed-source] |
| summarize_task | `SummarizeTaskHandler` | Context compaction. | [confirmed-source] |
| report_bug | `ReportBugHandler` | GitHub issue URL flow. | [confirmed-source] |
| new_rule | `SharedToolHandler` -> `WriteToFileToolHandler` | Rule-file write. | [confirmed-source] |
| apply_patch | `ApplyPatchHandler` | Multi-action patch. | [confirmed-source] |
| generate_explanation | `GenerateExplanationToolHandler` | Diff explanation workflow. | [confirmed-source] |
| use_skill | `UseSkillToolHandler` | Skill instruction load. | [confirmed-source] |
| use_subagents | `UseSubagentsToolHandler` | Delegated agent runs. | [confirmed-source] |

## Drift Watch

- Watch `src/shared/tools.ts`, `src/core/task/tools/ToolExecutorCoordinator.ts`, and every file under `src/core/task/tools/handlers/`. [confirmed-source]
