# cline-repo-truth-report-for-gateway-builder.md

> Commit analyzed: `8bbd1ea0f1f2dc7093316767411de32c5922ca0c`.
>
> Scope: static repository analysis only. No runtime Cline instance, extension host, MCP server, browser, provider API, terminal UI, or VS Code webview was exercised. [confirmed-source]

## 1. Executive Summary

- The repo is sufficient to build a **static, deterministic observe-only gateway manifest** for Cline's built-in tool universe, handler dispatch map, prompt/spec files, and major approval paths. [confirmed-source]
- The repo is **not sufficient by itself** to prove runtime behavior of external systems such as MCP servers, provider-native tool-call streaming, browser sessions, terminals, VS Code host APIs, or user approval UI. Those require runtime validation. [source-derived]
- Biggest useful findings: the canonical built-in tool IDs are in `src/shared/tools.ts`; handlers are registered from that enum through `ToolExecutor.registerToolHandlers()` into `ToolExecutorCoordinator.toolHandlersMap`; native dynamic MCP tool names use `server.uid + "0mcp0" + tool.name`; dynamic subagent tool names are generated from YAML configs under `~/Documents/Cline/Agents`. [confirmed-source]
- Biggest gaps / unknowns: live MCP server behavior, exact provider-specific malformed tool-call recovery, terminal cancellation semantics, browser/network side effects, checkpoint timing under real VS Code, and hook/approval UI race behavior are not provable statically. [unknown]
- A future builder should **not assume** every enum value is always prompt-exposed, every prompt-exposed tool has a normal system-prompt file, every read-classified tool is side-effect-free externally, or every provider emits the same tool-call representation. [source-derived]

Subreports added with this report:

- [01-tool-universe-and-handler-map.md](./01-tool-universe-and-handler-map.md)
- [02-tool-execution-pipeline.md](./02-tool-execution-pipeline.md)
- [03-mcp-and-subagents.md](./03-mcp-and-subagents.md)
- [04-skills-rules-context-and-condense.md](./04-skills-rules-context-and-condense.md)
- [05-provider-model-and-tool-call-formats.md](./05-provider-model-and-tool-call-formats.md)
- [06-gateway-design-implications.md](./06-gateway-design-implications.md)

## 2. Repo / Commit / Methodology

- Commit hash analyzed: `8bbd1ea0f1f2dc7093316767411de32c5922ca0c`. [confirmed-source]
- Search strategy: inspected required files first, then followed imports/call paths with `rg`, `find`, `sed`, and targeted source reads. [confirmed-source]
- Key directories inspected: `src/shared`, `src/core/task`, `src/core/task/tools`, `src/core/prompts/system-prompt`, `src/core/prompts/system-prompt-legacy`, `src/core/api`, `src/services/mcp`, `src/core/context`, `src/core/hooks`, `src/core/permissions`, `src/core/ignore`, `src/integrations`, and selected shared message/proto files. [confirmed-source]
- Explicit limitations: no dependencies were installed; no tests, builds, extension launches, provider calls, MCP calls, browser sessions, terminal commands through Cline, or generated gateway code were run. [confirmed-source]

## 3. Cline Architecture Map

```text
provider stream
  -> src/core/task/index.ts stream loop
  -> native tool deltas: StreamResponseHandler.ToolUseHandler
  -> XML/non-native text: parseAssistantMessageV2
  -> Task.presentAssistantMessage
  -> ToolExecutor.executeTool
  -> ToolExecutorCoordinator.getHandler/execute
  -> concrete handler
  -> ToolResultUtils.pushToolResult
  -> taskState.userMessageContent returned to next model request
```

- High-level extension architecture: `Task` orchestrates provider streaming, conversation state, assistant-message presentation, tool execution, context state, checkpoints, and callbacks into VS Code/webview services. [source-derived]
- Task lifecycle: provider chunks are consumed in `src/core/task/index.ts`; text chunks are parsed through `parseAssistantMessageV2`, native chunks are processed through `ToolUseHandler`, and resulting `ToolUse` blocks are presented/executed. [confirmed-source]
- Tool lifecycle: `ToolExecutor` constructs a `TaskConfig`, registers handlers from `toolUseNames`, enforces plan-mode restrictions and one-tool/parallel semantics, executes through `ToolExecutorCoordinator`, runs post-use hooks, and pushes tool results. [confirmed-source]
- Model/provider lifecycle: `getSystemPrompt()` returns a prompt and optional native `tools`; `ClineToolSet` chooses variants and provider converters; provider transform files normalize stream chunks to text/reasoning/tool-call chunks. [confirmed-source]
- State/context lifecycle: `TaskState`, `MessageStateHandler`, `ContextManager`, `FileContextTracker`, and checkpoint callbacks maintain in-memory/disk context, file-read optimizations, conversation truncation, and edit bookkeeping. [source-derived]

## 4. Canonical Built-In Tool Universe

Canonical file path: `src/shared/tools.ts`. Enum/list names: `ClineDefaultTool`, `toolUseNames`. Tool names are generated from enum values by `Object.values(ClineDefaultTool)`. Dynamic names are additionally held by `dynamicToolUseNamesByNamespace` and returned by `getToolUseNames()`. [confirmed-source]

| Tool ID | Category | Source Location | Confidence |
|---|---|---|---|
| ask_followup_question | task/control | `src/shared/tools.ts` enum `ASK` | [confirmed-source] |
| attempt_completion | completion | `src/shared/tools.ts` enum `ATTEMPT` | [confirmed-source] |
| execute_command | execute | `src/shared/tools.ts` enum `BASH` | [confirmed-source] |
| replace_in_file | write | `src/shared/tools.ts` enum `FILE_EDIT` | [confirmed-source] |
| read_file | read | `src/shared/tools.ts` enum `FILE_READ` | [confirmed-source] |
| write_to_file | write | `src/shared/tools.ts` enum `FILE_NEW` | [confirmed-source] |
| search_files | read | `src/shared/tools.ts` enum `SEARCH` | [confirmed-source] |
| list_files | read | `src/shared/tools.ts` enum `LIST_FILES` | [confirmed-source] |
| list_code_definition_names | read | `src/shared/tools.ts` enum `LIST_CODE_DEF` | [confirmed-source] |
| browser_action | browser/web | `src/shared/tools.ts` enum `BROWSER` | [confirmed-source] |
| use_mcp_tool | MCP | `src/shared/tools.ts` enum `MCP_USE` | [confirmed-source] |
| access_mcp_resource | MCP | `src/shared/tools.ts` enum `MCP_ACCESS` | [confirmed-source] |
| load_mcp_documentation | MCP/read | `src/shared/tools.ts` enum `MCP_DOCS` | [confirmed-source] |
| new_task | task/control | `src/shared/tools.ts` enum `NEW_TASK` | [confirmed-source] |
| plan_mode_respond | task/control | `src/shared/tools.ts` enum `PLAN_MODE` | [confirmed-source] |
| act_mode_respond | task/control | `src/shared/tools.ts` enum `ACT_MODE` | [confirmed-source] |
| focus_chain | task/control | `src/shared/tools.ts` enum `TODO` | [confirmed-source] |
| web_fetch | browser/web | `src/shared/tools.ts` enum `WEB_FETCH` | [confirmed-source] |
| web_search | browser/web | `src/shared/tools.ts` enum `WEB_SEARCH` | [confirmed-source] |
| condense | context/condense | `src/shared/tools.ts` enum `CONDENSE` | [confirmed-source] |
| summarize_task | context/condense | `src/shared/tools.ts` enum `SUMMARIZE_TASK` | [confirmed-source] |
| report_bug | browser/web | `src/shared/tools.ts` enum `REPORT_BUG` | [confirmed-source] |
| new_rule | skill/rule/write | `src/shared/tools.ts` enum `NEW_RULE` | [confirmed-source] |
| apply_patch | write | `src/shared/tools.ts` enum `APPLY_PATCH` | [confirmed-source] |
| generate_explanation | read/browser-ish UI | `src/shared/tools.ts` enum `GENERATE_EXPLANATION` | [confirmed-source] |
| use_skill | skill/rule | `src/shared/tools.ts` enum `USE_SKILL` | [confirmed-source] |
| use_subagents | subagent | `src/shared/tools.ts` enum `USE_SUBAGENTS` | [confirmed-source] |

Full plain list: see Appendix A. [confirmed-source]

## 5. Tool Prompt Definition Map

| Tool ID | Prompt Definition File | Model Variants | Params / Schema Summary | Confidence |
|---|---|---|---|---|
| ask_followup_question | `src/core/prompts/system-prompt/tools/ask_followup_question.ts` | Generic, native next-gen, native GPT-5 | `question`, `options` | [confirmed-source] |
| attempt_completion | `src/core/prompts/system-prompt/tools/attempt_completion.ts` | Generic, GPT-5, native next-gen, native GPT-5 | `result`, optional `command`, `task_progress` | [confirmed-source] |
| execute_command | `src/core/prompts/system-prompt/tools/execute_command.ts` | Generic, native GPT-5, native next-gen, Gemini 3 | `command`, `requires_approval`, optional `timeout` | [confirmed-source] |
| replace_in_file | `src/core/prompts/system-prompt/tools/replace_in_file.ts` | Generic, native next-gen, native GPT-5 | `path`/`absolutePath`, `diff` | [confirmed-source] |
| read_file | `src/core/prompts/system-prompt/tools/read_file.ts` | Generic, native GPT-5, native next-gen | `path`, optional `start_line`, `end_line` | [confirmed-source] |
| write_to_file | `src/core/prompts/system-prompt/tools/write_to_file.ts` | Generic, native next-gen, native GPT-5 | `path`/`absolutePath`, `content` | [confirmed-source] |
| search_files | `src/core/prompts/system-prompt/tools/search_files.ts` | Generic, native next-gen, native GPT-5 | `path`, `regex`, optional `file_pattern` | [confirmed-source] |
| list_files | `src/core/prompts/system-prompt/tools/list_files.ts` | Generic, native GPT-5, native next-gen | `path`, optional `recursive` | [confirmed-source] |
| list_code_definition_names | `src/core/prompts/system-prompt/tools/list_code_definition_names.ts` | Generic, native GPT-5, native next-gen | `path` | [confirmed-source] |
| browser_action | `src/core/prompts/system-prompt/tools/browser_action.ts` | Generic, native next-gen | `action`, `url`, `coordinate`, `text` | [confirmed-source] |
| use_mcp_tool | `src/core/prompts/system-prompt/tools/use_mcp_tool.ts` plus dynamic native MCP specs in `ClineToolSet.mcpToolToClineToolSpec` | Generic; native dynamic specs | XML params: `server_name`, `tool_name`, `arguments`; native name encodes server/tool | [confirmed-source] |
| access_mcp_resource | `src/core/prompts/system-prompt/tools/access_mcp_resource.ts` | Generic, native GPT-5, next-gen/GPT aliases | `server_name`, `uri` | [confirmed-source] |
| load_mcp_documentation | `src/core/prompts/system-prompt/tools/load_mcp_documentation.ts` | Generic | no params | [confirmed-source] |
| new_task | `src/core/prompts/system-prompt/tools/new_task.ts` | Generic | `context` | [confirmed-source] |
| plan_mode_respond | `src/core/prompts/system-prompt/tools/plan_mode_respond.ts` | Generic, native GPT-5, Gemini 3, native next-gen | `response`, optional `needs_more_exploration`, `task_progress` | [confirmed-source] |
| act_mode_respond | `src/core/prompts/system-prompt/tools/act_mode_respond.ts` | Native GPT-5, native next-gen, Gemini 3 | `response`, `task_progress` | [confirmed-source] |
| focus_chain | `src/core/prompts/system-prompt/tools/focus_chain.ts` | Generic | focus-chain task progress text | [confirmed-source] |
| web_fetch | `src/core/prompts/system-prompt/tools/web_fetch.ts` | Generic, native next-gen, native GPT-5 | `url`, `prompt` | [confirmed-source] |
| web_search | `src/core/prompts/system-prompt/tools/web_search.ts` | Generic, native next-gen, native GPT-5 | `query`, `allowed_domains`, `blocked_domains` | [confirmed-source] |
| condense | `src/core/prompts/commands.ts` command-specific prompt | Slash/command explicit instructions | `context` | [confirmed-source] |
| summarize_task | `src/core/prompts/contextManagement.ts` compaction prompt | Context-management prompt only | `context` | [confirmed-source] |
| report_bug | `src/core/prompts/commands.ts` command-specific prompt | Explicit report-bug command instructions | `title`, `what_happened`, `steps_to_reproduce`, `api_request_output`, `additional_context` | [confirmed-source] |
| new_rule | `src/core/prompts/commands.ts` command-specific prompt | Explicit rule-creation instructions | `path`, `content` via shared write handler | [confirmed-source] |
| apply_patch | `src/core/prompts/system-prompt/tools/apply_patch.ts` | Native GPT-5, GPT-5 | `input` | [confirmed-source] |
| generate_explanation | `src/core/prompts/system-prompt/tools/generate_explanation.ts`; also command guidance in `src/core/prompts/commands.ts` | Generic | `title`, `from_ref`, optional `to_ref` | [confirmed-source] |
| use_skill | `src/core/prompts/system-prompt/tools/use_skill.ts` and skills component | Generic | `skill_name` | [confirmed-source] |
| use_subagents | `src/core/prompts/system-prompt/tools/subagent.ts`; dynamic specs in `ClineToolSet.getDynamicSubagentToolSpecs` | Generic; dynamic native subagent tools | generic: `prompt_1`..`prompt_5`; dynamic: `prompt` | [confirmed-source] |

## 6. Tool Handler / Executor Map

| Tool ID | Handler File | Handler Class | Dispatch Mapping Location | Confidence |
|---|---|---|---|---|
| ask_followup_question | `src/core/task/tools/handlers/AskFollowupQuestionToolHandler.ts` | `AskFollowupQuestionToolHandler` | `ToolExecutorCoordinator.toolHandlersMap` | [confirmed-source] |
| attempt_completion | `src/core/task/tools/handlers/AttemptCompletionHandler.ts` | `AttemptCompletionHandler` | `ToolExecutorCoordinator.toolHandlersMap` | [confirmed-source] |
| execute_command | `src/core/task/tools/handlers/ExecuteCommandToolHandler.ts` | `ExecuteCommandToolHandler` | `ToolExecutorCoordinator.toolHandlersMap` | [confirmed-source] |
| replace_in_file | `src/core/task/tools/handlers/WriteToFileToolHandler.ts` | `SharedToolHandler(FILE_EDIT, WriteToFileToolHandler)` | `ToolExecutorCoordinator.toolHandlersMap` | [confirmed-source] |
| read_file | `src/core/task/tools/handlers/ReadFileToolHandler.ts` | `ReadFileToolHandler` | `ToolExecutorCoordinator.toolHandlersMap` | [confirmed-source] |
| write_to_file | `src/core/task/tools/handlers/WriteToFileToolHandler.ts` | `WriteToFileToolHandler` | `ToolExecutorCoordinator.toolHandlersMap` | [confirmed-source] |
| search_files | `src/core/task/tools/handlers/SearchFilesToolHandler.ts` | `SearchFilesToolHandler` | `ToolExecutorCoordinator.toolHandlersMap` | [confirmed-source] |
| list_files | `src/core/task/tools/handlers/ListFilesToolHandler.ts` | `ListFilesToolHandler` | `ToolExecutorCoordinator.toolHandlersMap` | [confirmed-source] |
| list_code_definition_names | `src/core/task/tools/handlers/ListCodeDefinitionNamesToolHandler.ts` | `ListCodeDefinitionNamesToolHandler` | `ToolExecutorCoordinator.toolHandlersMap` | [confirmed-source] |
| browser_action | `src/core/task/tools/handlers/BrowserToolHandler.ts` | `BrowserToolHandler` | `ToolExecutorCoordinator.toolHandlersMap` | [confirmed-source] |
| use_mcp_tool | `src/core/task/tools/handlers/UseMcpToolHandler.ts` | `UseMcpToolHandler` | `ToolExecutorCoordinator.toolHandlersMap`; dynamic MCP name normalization in `getHandler` | [confirmed-source] |
| access_mcp_resource | `src/core/task/tools/handlers/AccessMcpResourceHandler.ts` | `AccessMcpResourceHandler` | `ToolExecutorCoordinator.toolHandlersMap` | [confirmed-source] |
| load_mcp_documentation | `src/core/task/tools/handlers/LoadMcpDocumentationHandler.ts` | `LoadMcpDocumentationHandler` | `ToolExecutorCoordinator.toolHandlersMap` | [confirmed-source] |
| new_task | `src/core/task/tools/handlers/NewTaskHandler.ts` | `NewTaskHandler` | `ToolExecutorCoordinator.toolHandlersMap` | [confirmed-source] |
| plan_mode_respond | `src/core/task/tools/handlers/PlanModeRespondHandler.ts` | `PlanModeRespondHandler` | `ToolExecutorCoordinator.toolHandlersMap` | [confirmed-source] |
| act_mode_respond | `src/core/task/tools/handlers/ActModeRespondHandler.ts` | `ActModeRespondHandler` | `ToolExecutorCoordinator.toolHandlersMap` | [confirmed-source] |
| focus_chain | none registered | `undefined` mapping | `ToolExecutorCoordinator.toolHandlersMap` returns `undefined` | [confirmed-source] |
| web_fetch | `src/core/task/tools/handlers/WebFetchToolHandler.ts` | `WebFetchToolHandler` | `ToolExecutorCoordinator.toolHandlersMap` | [confirmed-source] |
| web_search | `src/core/task/tools/handlers/WebSearchToolHandler.ts` | `WebSearchToolHandler` | `ToolExecutorCoordinator.toolHandlersMap` | [confirmed-source] |
| condense | `src/core/task/tools/handlers/CondenseHandler.ts` | `CondenseHandler` | `ToolExecutorCoordinator.toolHandlersMap` | [confirmed-source] |
| summarize_task | `src/core/task/tools/handlers/SummarizeTaskHandler.ts` | `SummarizeTaskHandler` | `ToolExecutorCoordinator.toolHandlersMap` | [confirmed-source] |
| report_bug | `src/core/task/tools/handlers/ReportBugHandler.ts` | `ReportBugHandler` | `ToolExecutorCoordinator.toolHandlersMap` | [confirmed-source] |
| new_rule | `src/core/task/tools/handlers/WriteToFileToolHandler.ts` | `SharedToolHandler(NEW_RULE, WriteToFileToolHandler)` | `ToolExecutorCoordinator.toolHandlersMap` | [confirmed-source] |
| apply_patch | `src/core/task/tools/handlers/ApplyPatchHandler.ts` | `ApplyPatchHandler` | `ToolExecutorCoordinator.toolHandlersMap` | [confirmed-source] |
| generate_explanation | `src/core/task/tools/handlers/GenerateExplanationToolHandler.ts` | `GenerateExplanationToolHandler` | `ToolExecutorCoordinator.toolHandlersMap` | [confirmed-source] |
| use_skill | `src/core/task/tools/handlers/UseSkillToolHandler.ts` | `UseSkillToolHandler` | `ToolExecutorCoordinator.toolHandlersMap` | [confirmed-source] |
| use_subagents | `src/core/task/tools/handlers/SubagentToolHandler.ts` | `UseSubagentsToolHandler` | `ToolExecutorCoordinator.toolHandlersMap`; dynamic subagent tool fallback | [confirmed-source] |

## 7. Tool Category Policy for External Gateway

| Tool ID | Recommended Category | Mutates Workspace? | Executes Commands? | Network/External? | Approval Needed? | Gateway Recommendation |
|---|---|---:|---:|---:|---|---|
| ask_followup_question | task/control | No | No | User/UI | User input | allow observe; log prompt/options [source-derived] |
| attempt_completion | completion | No by default; optional command can execute | Optional | User/UI | completion review; command approval | gate completion and optional command [confirmed-source] |
| execute_command | execute | Unknown/possible | Yes | Possible | Yes by default | block in observe-only; require policy approval [confirmed-source] |
| replace_in_file | write | Yes | No | No | Yes/path auto-approval possible | approve-gate, path validate, diff log [confirmed-source] |
| read_file | read | No | No | No | Auto-approvable | allow read if path policy passes [confirmed-source] |
| write_to_file | write | Yes | No | No | Yes/path auto-approval possible | approve-gate, full content snapshot [confirmed-source] |
| search_files | read | No | No | No | Auto-approvable | allow with path/regex limits [source-derived] |
| list_files | read | No | No | No | Auto-approvable | allow with path limits [confirmed-source] |
| list_code_definition_names | read | No | No | No | Auto-approvable | allow with parser limits [source-derived] |
| browser_action | browser/web | No workspace mutation | No | Yes | Yes/auto-browser possible | quarantine until browser policy exists [confirmed-source] |
| use_mcp_tool | MCP | Unknown | Unknown | Yes/external server | Yes/MCP auto-approval possible | quarantine by server/tool namespace [confirmed-source] |
| access_mcp_resource | MCP | No local mutation expected | No | Yes/external server | Yes/MCP auto-approval possible | quarantine by server/resource [confirmed-source] |
| load_mcp_documentation | MCP | No | No | Uses MCP state | No explicit approval found | allow only as read after MCP inventory [source-derived] |
| new_task | task/control | New task state | No | Provider/subtask possible | User/control | approval gate; log context [source-derived] |
| plan_mode_respond | task/control | No | No | User/UI | No | allow; log response [confirmed-source] |
| act_mode_respond | task/control | No | No | User/UI | No | allow; log response [confirmed-source] |
| focus_chain | task/control | Task progress state | No | No | No handler registered | quarantine until runtime behavior understood [confirmed-source] |
| web_fetch | browser/web | No | No | Yes | Browser auto setting | quarantine/allowlist URLs [confirmed-source] |
| web_search | browser/web | No | No | Yes | Browser auto setting | quarantine/allowlist domains [confirmed-source] |
| condense | context/condense | Context truncation | No | User/UI | User accepts/feedback | approval-gate; snapshot history [confirmed-source] |
| summarize_task | context/condense | Context compaction | No | Hooks may run | Hook can cancel | approval/observe; preserve pre/post context [confirmed-source] |
| report_bug | browser/web | No workspace mutation | No | Opens GitHub issue URL if accepted | User confirmation | quarantine network/open-url [confirmed-source] |
| new_rule | skill/rule | Yes | No | No | Yes/path auto-approval possible | high-risk write; approve-gate [confirmed-source] |
| apply_patch | write | Yes | No | No | Yes/path auto-approval possible | high-risk patch; approve-gate [confirmed-source] |
| generate_explanation | read/browser-ish UI | No intended workspace write | No | Provider call/UI comments possible | No normal approval found | quarantine initially; it invokes AI explanation workflow [source-derived] |
| use_skill | skill/rule | No direct mutation | No | Reads global/project/remote skills | No explicit approval found | allow read-only but log loaded instruction [confirmed-source] |
| use_subagents | subagent | Indirect possible through allowed tools | Subagents default allow `execute_command` | Provider calls | Yes/auto possible | quarantine/approval; treat as delegated agent [confirmed-source] |

## 8. Dynamic Tool Surfaces

- MCP native dynamic tools are generated by `mcpToolToClineToolSpec()` with names shaped as `server.uid + CLINE_MCP_TOOL_IDENTIFIER + mcpTool.name`, where `CLINE_MCP_TOOL_IDENTIFIER` is `0mcp0`; names over 64 characters are skipped. [confirmed-source]
- Native MCP dynamic names are normalized in `ToolUseHandler.getPartialToolUsesAsContent()` into `use_mcp_tool` with `server_name`, `tool_name`, and JSON `arguments`; `ToolExecutorCoordinator.getHandler()` also normalizes any name containing `0mcp0` to the `use_mcp_tool` handler. [confirmed-source]
- Dynamic subagent tools are loaded from YAML files under `~/Documents/Cline/Agents`; names are generated by `buildSubagentToolName()` with prefix `use_subagent_`, sanitization, collision suffixes, and max length 64. [confirmed-source]
- `AgentConfigLoader.rebuildDynamicToolMappings()` calls `setDynamicToolUseNames("subagent", names)`, so the XML parser can recognize dynamic subagent tags through `getToolUseNames()`. [confirmed-source]
- Unknown tool names: `ToolExecutor.execute()` returns `false` when the coordinator has no handler; subagent runs return a tool error for unavailable/unregistered tools. [confirmed-source]

## 9. MCP Deep Dive

- MCP config/discovery is centered in `src/services/mcp/McpHub.ts`, which watches the MCP settings file, creates stdio/SSE/streamable HTTP transports, connects clients, fetches tools/resources/templates/prompts, tracks disabled state, and stores server `uid`s. [confirmed-source]
- `use_mcp_tool` validates `server_name`, `tool_name`, parses `arguments` as JSON, runs approval unless globally/MCP-tool auto-approved, runs PreToolUse hook after approval, calls `mcpHub.callTool`, emits notifications/responses, truncates large text, and returns text/images if the model supports images. [confirmed-source]
- `access_mcp_resource` validates `server_name` and `uri`, asks/auto-approves through `use_mcp_server` UI, runs PreToolUse, calls `mcpHub.readResource`, concatenates text resources, truncates, and returns a formatted result. [confirmed-source]
- `load_mcp_documentation` calls `loadMcpDocumentation(mcpHub)` and returns documentation/error; no explicit user approval path was found in the handler. [confirmed-source]
- External gateway classification: every MCP call should be treated as external/network and potentially arbitrary side effect, regardless of whether Cline's surface says tool/resource. [inferred]

## 10. Subagent Deep Dive

- `use_subagents` accepts up to five generic prompts or, for dynamic configured subagent tools, one `prompt`/`prompt_1`. [confirmed-source]
- `AgentConfigLoader` reads YAML frontmatter/body configs from `~/Documents/Cline/Agents`, validates tool enum values and skills, watches the directory with chokidar, and rebuilds dynamic tool-name mappings. [confirmed-source]
- `SubagentBuilder` defaults allowed tools to `read_file`, `list_files`, `search_files`, `list_code_definition_names`, `execute_command`, `use_skill`, and `attempt_completion`; configured tools can override, and `attempt_completion` is always included. [confirmed-source]
- `SubagentRunner` creates a separate conversation, can use native or XML tool calls, executes allowed tools through a sub-coordinator, uses background command execution with suppressed user interaction, and requires `attempt_completion` for success. [confirmed-source]
- Approval path: `use_subagents` itself is approval/auto-approval gated, but once approved, allowed subagent tools execute inside the subagent runner according to its constrained config; command execution is background/suppressed. [confirmed-source]
- Determinism: subagents are model-driven delegated agents, not deterministic enough to trust without gateway quarantine and per-tool logging. [source-derived]

## 11. Skills and Rules

- `use_skill` lazily discovers available skills, validates `skill_name`, loads the skill body, returns instructions to the model, and tells the model not to call `use_skill` again. [confirmed-source]
- Skill discovery scans global/project skill directories for subdirectories containing `SKILL.md`; frontmatter must include `name` and `description`, and the name must match the directory. Remote skills are parsed from remote config entries and can override disk/project entries. [confirmed-source]
- Skill activation is model-driven: the system prompt skills section lists available names/descriptions and instructs the model to call `use_skill` when a request matches. [confirmed-source]
- `.clinerules` loading reads global, local, and remote rules, supports directory and legacy file forms, excludes workflows/hooks/skills from local rule scans, evaluates YAML frontmatter conditionals, and fails open for malformed rule frontmatter by preserving raw content. [confirmed-source]
- Difference from Claude Code-style skills: this repo's skill mechanism is explicit `use_skill` tool activation with Cline-specific scan/toggle/remote-config logic, not a generic hidden filesystem skill injection model. [source-derived]
- Gateway implication: log the exact skill/rule instructions inserted, because they change model behavior without directly mutating workspace. [inferred]

## 12. Tool Execution Pipeline

1. Provider chunks stream through `src/core/task/index.ts`; native `tool_calls` are accumulated by `ToolUseHandler`, while text/XML is parsed by `parseAssistantMessageV2`. [confirmed-source]
2. `Task.processNativeToolCalls()` replaces assistant content with text blocks plus native-derived `ToolUse` blocks and resets presentation indices. [confirmed-source]
3. `Task.presentAssistantMessage()` runs safe read-only tools in parallel with initial checkpoint but waits for checkpoint before unsafe tools. [confirmed-source]
4. `ToolExecutor.executeTool()` calls private `execute()`, which checks handler existence, canonicalizes `attempt_completion` `response` to `result`, enforces reject/one-tool/plan-mode restrictions, closes browser for non-browser tools, handles partial UI, and executes complete blocks. [confirmed-source]
5. Concrete handlers validate required params, ask/auto-approve where applicable, run PreToolUse hooks after approval, perform work, and return `ToolResponse`. [source-derived]
6. `ToolExecutor.handleCompleteBlock()` pushes results with `ToolResultUtils.pushToolResult()`, runs repeated-tool loop detection, records last tool, runs PostToolUse hooks, and updates focus chain progress. [confirmed-source]

## 13. Validation / Permissions / Auto-Approval

- Parameter validation is mostly handler-local; `ToolValidator.assertRequiredParams()` exists but many handlers manually validate required params and call `sayAndCreateMissingParamError`. [confirmed-source]
- Missing parameters increment `consecutiveMistakeCount` in many handlers and return tool-error messages to the model. [confirmed-source]
- Path validation uses `.clineignore` via `ToolValidator.checkClineIgnorePath()` and/or handler-specific path resolution; command read attempts are checked by `ClineIgnoreController.validateCommand()`. [confirmed-source]
- Command permission handling uses `CLINE_COMMAND_PERMISSIONS` JSON allow/deny patterns; chained commands are parsed into segments, redirects are denied unless `allowRedirects` is true, and deny rules take precedence. [confirmed-source]
- Auto-approval settings cover read files, edit files, safe/all commands, browser/web, MCP, and subagents; `yoloModeToggled` and `autoApproveAllToggled` broadly approve many tools. [confirmed-source]
- Strict plan mode blocks `write_to_file`, `replace_in_file`, `new_rule`, and `apply_patch` in plan mode. [confirmed-source]
- External enforcement is still needed because model-provided `requires_approval`, MCP tool auto-approval, subagent delegation, provider tool-call validity, and command side effects cannot be fully proven by Cline's static checks. [source-derived]

## 14. File Mutation Tools

- `write_to_file`: params are `path`/`absolutePath` plus `content`; validates required params, `.clineignore`, path resolution, opens diff view, asks or auto-approves by path, saves through `DiffViewProvider`, tracks file context, invalidates file-read cache, and returns success/error text. [confirmed-source]
- `replace_in_file`: params are `path`/`absolutePath` plus `diff`; shares `WriteToFileToolHandler`, constructs new content from search/replace blocks, reports diff errors with original content when matching fails, and uses the same approval/save flow. [confirmed-source]
- `apply_patch`: param is `input`; parses custom patch actions, loads needed files, validates paths, prepares each file change, asks/auto-approves per file, then saves/adds/deletes/moves and tracks file context. [confirmed-source]
- `new_rule`: enum maps to `SharedToolHandler(NEW_RULE, WriteToFileToolHandler)` and command prompt instructs rule-file creation; treat as high-risk because it writes model instructions that affect future behavior. [confirmed-source]
- Safest gateway policy: block in observe-only; later require path allowlist, exact before/after diff capture, checkpoint presence, user approval, and post-save verification. [inferred]

## 15. Command Execution

- `execute_command` requires `command` and `requires_approval`; optional `timeout` is used when yolo/background execution is active, defaulting to 30 seconds or 300 seconds for likely long-running commands. [confirmed-source]
- Multi-root commands can use an `@workspace:` prefix to select execution directory. [confirmed-source]
- `CLINE_COMMAND_PERMISSIONS` validation runs before `.clineignore` command validation and before approval/execution. [confirmed-source]
- Auto-approval depends on model-supplied `requires_approval` plus user settings: safe commands can auto-run if safe-command auto-approval is on; risky commands require both safe and all-command settings; subagent command execution bypasses interactive approval in the subagent runner. [confirmed-source]
- Result shape comes from `executeCommandTool` callback; file-read cache is cleared after non-rejected command execution because commands can mutate files unpredictably. [confirmed-source]
- Safest gateway policy: deny by default, require explicit allowlist, parse shell segments independently, block redirects/subshells unless explicitly allowed, and capture cwd/stdout/stderr/exit/cancel/timeout. [inferred]

## 16. Browser / Web Tools

- `browser_action` uses `BrowserSession` through a handler and is treated as a read-only tool for initial checkpoint parallelism, but it can navigate/click/type in an external browser session. [source-derived]
- `web_fetch` and `web_search` are auto-approved under the browser setting and call network-facing web services/URL fetch/search handlers. [confirmed-source]
- `report_bug` creates and opens a GitHub issue URL after user acceptance, so it is an external browser/network surface. [confirmed-source]
- Risks: URL exfiltration, prompt injection from fetched content, browser session state, screenshots/images, and provider-visible content. [inferred]
- Gateway policy: quarantine initially; later allowlist URL schemes/domains, strip secrets, capture request/response metadata, and separate network read from browser-control actions. [inferred]

## 17. Context / Condense / Summary / Completion

- `condense` asks the user to accept/provide feedback on a supplied context summary; if accepted, it computes a conversation deletion range, saves messages/history, and triggers standard truncation notice updates. [confirmed-source]
- `summarize_task` validates `context`, runs `PreCompact` hook when enabled, reads optional required files from the summary with limits, updates context history/deleted ranges, and returns continuation context. [confirmed-source]
- `attempt_completion` presents completion, may save checkpoint, may optionally execute a command, asks for user feedback, and can set task completion flow. [confirmed-source]
- `ask_followup_question` requests user input; in YOLO mode it cannot obtain input and returns an instruction for the model to proceed with tools. [confirmed-source]
- Long-session risk: compaction/truncation may remove evidence that an external gateway would want for audit unless the gateway snapshots raw messages before compaction. [inferred]
- False-completion risk: `attempt_completion` is model-driven and should be checked externally against pending edits/tests/user criteria. [inferred]

## 18. Provider / Model Integration

- OpenAI-compatible native tools are generated by `toolSpecFunctionDefinition()`; Anthropic/Bedrock/Minimax use input schemas; Gemini/Vertex Gemini use function declarations; OpenAI Responses API tools are converted by response-tool helpers. [confirmed-source]
- Provider transform files under `src/core/api/transform/` normalize provider-specific streams to `text`, `reasoning`, `usage`, and `tool_calls`. [confirmed-source]
- Local model paths exist through providers such as `ollama.ts`, `lmstudio.ts`, `vllm`-like OpenAI-compatible providers, and `litellm.ts`; they still share Cline's common tool-call normalization where possible. [source-derived]
- Tool-call formats differ: XML tags are parsed from text by `parseAssistantMessageV2`, while native streaming tool calls are accumulated by `ToolUseHandler` and mapped into Cline `ToolUse` blocks. [confirmed-source]
- Local model failure risks: malformed JSON, partial tool args, wrong tool names, unsupported native tools, hallucinated `requires_approval`, and XML tag drift. [source-derived]
- Gateway implication: normalize requests before enforcement, retain original provider chunk/tool-call IDs, and quarantine unknown names/invalid schemas. [inferred]

## 19. Observability / Hooks / Audit

- PreToolUse hooks are run by individual handlers after approval but before operation; PostToolUse hooks run in `ToolExecutor.handleCompleteBlock()` after execution and cannot block according to comments/flow. [confirmed-source]
- PreCompact hooks can cancel summarization/compaction. [confirmed-source]
- Tool usage telemetry captures model/provider/approval/native-tool metadata in many handlers. [confirmed-source]
- Task state includes tool-use ID maps, last tool, rejection flags, file read cache, edited-file flags, context deletion range, and abort state. [confirmed-source]
- Webview/extension messages expose ask/say categories, tool UI payloads, subagent usage/status, MCP notifications, command permission denials, and checkpoint-related messages. [source-derived]
- Cline alone cannot prove external side effects of commands, MCP tools, browser actions, or network fetches beyond its requested invocation and returned output. [inferred]
- Best gateway audit hooks: intercept model tool request, normalized tool call, approval decision, handler start/end, raw tool result, file diff/checkpoint IDs, provider IDs, and post-compaction message snapshots. [inferred]

## 20. Checkpoint / Rollback / File-State Handling

- `saveCheckpoint` is passed into `TaskConfig` and called by completion and file-mutation flows through callbacks/diff providers; initial checkpoint gating is visible in `Task.presentAssistantMessage()` with read-only tools allowed to proceed while unsafe tools wait. [confirmed-source]
- `FileContextTracker` is used by mutation tools to mark files edited and track context; command execution clears file-read cache because side effects are unknown. [confirmed-source]
- Rollback behavior is integrated with checkpoint/file-state services elsewhere in the repo but was not runtime-tested. [source-derived]
- Builder workflow should require a checkpoint before approving writes/commands, capture pre/post file hashes, and verify rollback availability before enforcement. [inferred]

## 21. Gateway Design Implications

### Recommended Tool Categories

Use: `read`, `write`, `execute`, `browser/web`, `MCP`, `subagent`, `skill/rule`, `task/control`, `completion`, `context/condense`, and `unknown/quarantine`. [inferred]

### Recommended Initial Policy

- Start observe-only; do not block Cline until the gateway can prove its classification matches real Cline behavior. [inferred]
- Allow read-only tools only after path-policy simulation; log all tool calls/results. [inferred]
- Deny/quarantine unknown tool names, dynamic MCP native names, dynamic subagent names, command execution, file mutation, browser/web, and completion claims until reviewed. [inferred]
- Watch `src/shared/tools.ts`, `ToolExecutorCoordinator`, all handlers, prompt tool files, provider transforms, MCP/subagent loaders, auto-approval, permissions, context, and hooks for drift. [confirmed-source]

### Suggested Static Manifest

```json
{
  "commit": "8bbd1ea0f1f2dc7093316767411de32c5922ca0c",
  "canonicalToolEnum": "src/shared/tools.ts:ClineDefaultTool",
  "dynamicNamespaces": ["mcp-native", "subagent"],
  "defaultPolicy": "observe_only_quarantine_unknown",
  "tools": {
    "read_file": { "category": "read", "approval": "path_policy", "handler": "ReadFileToolHandler" },
    "write_to_file": { "category": "write", "approval": "required", "handler": "WriteToFileToolHandler" },
    "execute_command": { "category": "execute", "approval": "required", "handler": "ExecuteCommandToolHandler" },
    "use_mcp_tool": { "category": "MCP", "approval": "required", "dynamic": true },
    "use_subagents": { "category": "subagent", "approval": "required", "dynamic": true }
  }
}
```

## 22. Source-of-Truth File List

| Purpose | File Path | Why It Matters | Confidence |
|---|---|---|---|
| Canonical tool IDs | `src/shared/tools.ts` | enum, toolUseNames, dynamic names, READ_ONLY_TOOLS | [confirmed-source] |
| Tool executor | `src/core/task/ToolExecutor.ts` | TaskConfig, plan restrictions, execution/push/hook flow | [confirmed-source] |
| Handler dispatch | `src/core/task/tools/ToolExecutorCoordinator.ts` | enum-to-handler map and dynamic fallback | [confirmed-source] |
| Validation | `src/core/task/tools/ToolValidator.ts` | required-param and clineignore helpers | [confirmed-source] |
| Auto approval | `src/core/task/tools/autoApprove.ts` | settings/yolo/auto-approve categories | [confirmed-source] |
| Handlers | `src/core/task/tools/handlers/` | actual tool effects and approval behavior | [confirmed-source] |
| Prompt specs | `src/core/prompts/system-prompt/tools/` | model-facing tool specs | [confirmed-source] |
| Prompt registry | `src/core/prompts/system-prompt/registry/ClineToolSet.ts` | variants, native conversion, dynamic MCP/subagent specs | [confirmed-source] |
| Tool schema conversion | `src/core/prompts/system-prompt/spec.ts` | OpenAI/Anthropic/Gemini tool schemas | [confirmed-source] |
| XML parser | `src/core/assistant-message/parse-assistant-message.ts` | non-native tool parsing | [confirmed-source] |
| Native stream handling | `src/core/task/StreamResponseHandler.ts` | native tool deltas and MCP transformation | [confirmed-source] |
| Task stream loop | `src/core/task/index.ts` | provider chunks to tool execution | [confirmed-source] |
| Tool result formatting | `src/core/task/tools/utils/ToolResultUtils.ts` | result return to model | [confirmed-source] |
| MCP hub | `src/services/mcp/McpHub.ts` | MCP config/discovery/call/read | [confirmed-source] |
| MCP types | `src/shared/mcp.ts` | dynamic identifier and MCP result shapes | [confirmed-source] |
| Subagent loader | `src/core/task/tools/subagent/AgentConfigLoader.ts` | dynamic subagent config/names | [confirmed-source] |
| Subagent runner | `src/core/task/tools/subagent/SubagentRunner.ts` | delegated loop/tools/results | [confirmed-source] |
| Subagent builder | `src/core/task/tools/subagent/SubagentBuilder.ts` | allowed tools/model override/system suffix | [confirmed-source] |
| Skills | `src/core/context/instructions/user-instructions/skills.ts` | skill scan/toggle/load | [confirmed-source] |
| Rules | `src/core/context/instructions/user-instructions/cline-rules.ts` | global/local/remote rule loading | [confirmed-source] |
| Rule helpers | `src/core/context/instructions/user-instructions/rule-helpers.ts` | conditionals/toggles/create rule | [confirmed-source] |
| Context manager | `src/core/context/context-management/ContextManager.ts` | compaction/truncation/file-read optimization | [confirmed-source] |
| Permissions | `src/core/permissions/CommandPermissionController.ts` | command allow/deny parser | [confirmed-source] |
| Ignore | `src/core/ignore/ClineIgnoreController.ts` | `.clineignore` file/command checks | [confirmed-source] |
| Provider transforms | `src/core/api/transform/` | provider stream/tool-call normalization | [confirmed-source] |
| Provider implementations | `src/core/api/providers/` | OpenAI/local/Ollama/LM Studio/etc. paths | [confirmed-source] |
| Hooks | `src/core/hooks/` | PreToolUse/PostToolUse/PreCompact behavior | [confirmed-source] |
| Shared messages | `src/shared/ExtensionMessage.ts`, `src/shared/WebviewMessage.ts` | UI ask/say/result surfaces | [confirmed-source] |

## 23. Repo Drift Watchlist

| File/Directory | Why It Matters | Drift Risk |
|---|---|---|
| `src/shared/tools.ts` | canonical tool enum/dynamic names/read-only set | High |
| `src/core/task/tools/ToolExecutorCoordinator.ts` | handler dispatch/dynamic fallback | High |
| `src/core/task/ToolExecutor.ts` | pipeline, restrictions, hooks, result push | High |
| `src/core/task/tools/handlers/` | real side effects/approval paths | High |
| `src/core/prompts/system-prompt/tools/` | model-facing tool specs | High |
| `src/core/prompts/commands.ts` | command-only tools such as condense/new_rule/report_bug | Medium |
| `src/core/prompts/contextManagement.ts` | summarize_task/compaction prompt | Medium |
| `src/core/prompts/system-prompt/registry/ClineToolSet.ts` | native tools, MCP/subagent dynamic specs | High |
| `src/core/task/StreamResponseHandler.ts` | native tool-call normalization | High |
| `src/core/assistant-message/parse-assistant-message.ts` | XML tool parser | High |
| `src/services/mcp/` | MCP discovery/calls/auth/transports | High |
| `src/core/task/tools/subagent/` | dynamic subagent tools and runner | High |
| `src/core/context/instructions/user-instructions/` | skills/rules/workflows | Medium |
| `src/core/task/tools/autoApprove.ts` | yolo/auto-approval categories | High |
| `src/core/permissions/` | command policy semantics | High |
| `src/core/api/providers/`, `src/core/api/transform/` | provider/local model tool formats | High |
| `src/core/hooks/` | blocking/observability hooks | Medium |
| `src/core/context/context-management/` | condense/truncation | Medium |

## 24. Minimum Viable Observe-Only Gateway

- Build a static manifest from `ClineDefaultTool`, handler map, prompt/spec map, and categories above. [inferred]
- Quarantine any tool not in the static manifest, any name containing `0mcp0`, and any name starting `use_subagent_` unless dynamically inventoried. [inferred]
- Log normalized tool call, raw provider call if available, params, task ID, mode, model/provider, approval state, result summary, file paths, and checkpoint IDs. [inferred]
- Do not mutate, approve, deny, or execute; compare observed Cline behavior against gateway classification for multiple sessions/providers. [inferred]
- Explicitly record no mutation/no command/no browser enforcement during MVP. [inferred]

## 25. Path From Observe-Only to Enforcement

1. observe-only: classify/log without interfering. [inferred]
2. read-only enforcement: allow `read_file`, `list_files`, `search_files`, `list_code_definition_names` under path policy; quarantine others. [inferred]
3. write approval: add diff/checkpoint approval for `write_to_file`, `replace_in_file`, `apply_patch`, `new_rule`. [inferred]
4. command approval: add command parser/allowlist/denylist and require explicit approval for every `execute_command`. [inferred]
5. MCP namespace policies: inventory servers/tools/resources; approve by server/tool/resource and argument schema. [inferred]
6. subagent quarantine/approval: approve subagent config, allowed tools, model override, and per-subagent tool calls. [inferred]
7. completion validation: block/flag `attempt_completion` until user criteria/checks/diffs are satisfied. [inferred]

## 26. Builder Instructions

- Extract `ClineDefaultTool`, `toolUseNames`, `READ_ONLY_TOOLS`, `ToolExecutorCoordinator.toolHandlersMap`, prompt registry tool specs, and dynamic MCP/subagent naming logic. [confirmed-source]
- Implement manifest generation and drift tests first; do not implement live enforcement until observe-only logs match Cline behavior. [inferred]
- Avoid assuming docs equal runtime; prefer handlers and executor flow. [inferred]
- Verify with runtime: native and XML tool calls, malformed params, rejected approvals, yolo mode, strict plan mode, MCP dynamic tools, subagent dynamic tools, commands, browser/web, condense, and checkpoints. [unknown]
- Log all normalized and raw names, all params, approval source, result type, file before/after hashes, command cwd/exit/output, MCP server/tool/resource, subagent name/config/tools, skill/rule content identifiers, compaction ranges, and hook decisions. [inferred]
- Quarantine unknown tools, dynamic MCP/subagent names, write/execute/browser/MCP/subagent/completion/context compaction until policy exists. [inferred]
- Forbidden assumptions: enum equals exposed tool set, read-only equals harmless, auto-approval equals safe, model `requires_approval=false` is trustworthy, subagents are read-only, MCP tools are read-only, and completion proves success. [source-derived]

## 27. Unknowns / Runtime Validation Needed

- Exact extension-host approval UI and cancellation behavior under concurrent/partial tool streams. [unknown]
- Actual terminal execution implementation, cancellation, timeouts, output truncation, and background/VS Code terminal differences. [unknown]
- Browser session persistence, screenshots, credentials/cookies, and network timing. [unknown]
- MCP server auth, tool/resource side effects, notifications, timeouts, disabled/reconnect behavior, and remote config interactions. [unknown]
- Provider-specific native tool-call malformed JSON recovery across OpenAI, Anthropic, Gemini, Vertex, Ollama, LM Studio, OpenRouter, LiteLLM, and local OpenAI-compatible servers. [unknown]
- Checkpoint creation, rollback reliability, and file-state restoration in real VS Code workspaces. [unknown]
- Hook scripts' real execution environment and cancellation race cases. [unknown]
- Whether `focus_chain` is externally callable in normal runtime despite no registered handler in `ToolExecutorCoordinator`. [unknown]
- How prompt variants include/exclude command-only tools at runtime for specific slash commands. [unknown]

## 28. Appendix A — Raw Built-In Tool IDs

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

## 29. Appendix B — Proposed Static Tool Manifest

```json
{
  "version": 1,
  "repoCommit": "8bbd1ea0f1f2dc7093316767411de32c5922ca0c",
  "sourceOfTruth": {
    "toolEnum": "src/shared/tools.ts#ClineDefaultTool",
    "handlerMap": "src/core/task/tools/ToolExecutorCoordinator.ts#toolHandlersMap",
    "executor": "src/core/task/ToolExecutor.ts",
    "prompts": "src/core/prompts/system-prompt/tools"
  },
  "dynamicToolPatterns": [
    { "type": "mcp_native", "contains": "0mcp0", "policy": "quarantine_until_server_tool_policy" },
    { "type": "subagent", "prefix": "use_subagent_", "policy": "quarantine_until_agent_config_policy" }
  ],
  "tools": [
    { "id": "ask_followup_question", "category": "task/control", "mutatesWorkspace": false, "executesCommands": false, "external": "user_ui", "defaultPolicy": "allow_observe" },
    { "id": "attempt_completion", "category": "completion", "mutatesWorkspace": false, "executesCommands": "optional", "external": "user_ui", "defaultPolicy": "approval_gate" },
    { "id": "execute_command", "category": "execute", "mutatesWorkspace": "unknown_possible", "executesCommands": true, "external": "possible", "defaultPolicy": "deny_until_approved" },
    { "id": "replace_in_file", "category": "write", "mutatesWorkspace": true, "executesCommands": false, "external": false, "defaultPolicy": "approval_gate" },
    { "id": "read_file", "category": "read", "mutatesWorkspace": false, "executesCommands": false, "external": false, "defaultPolicy": "allow_path_policy" },
    { "id": "write_to_file", "category": "write", "mutatesWorkspace": true, "executesCommands": false, "external": false, "defaultPolicy": "approval_gate" },
    { "id": "search_files", "category": "read", "mutatesWorkspace": false, "executesCommands": false, "external": false, "defaultPolicy": "allow_path_policy" },
    { "id": "list_files", "category": "read", "mutatesWorkspace": false, "executesCommands": false, "external": false, "defaultPolicy": "allow_path_policy" },
    { "id": "list_code_definition_names", "category": "read", "mutatesWorkspace": false, "executesCommands": false, "external": false, "defaultPolicy": "allow_path_policy" },
    { "id": "browser_action", "category": "browser/web", "mutatesWorkspace": false, "executesCommands": false, "external": true, "defaultPolicy": "quarantine" },
    { "id": "use_mcp_tool", "category": "MCP", "mutatesWorkspace": "unknown", "executesCommands": "unknown", "external": true, "defaultPolicy": "quarantine" },
    { "id": "access_mcp_resource", "category": "MCP", "mutatesWorkspace": false, "executesCommands": false, "external": true, "defaultPolicy": "quarantine" },
    { "id": "load_mcp_documentation", "category": "MCP", "mutatesWorkspace": false, "executesCommands": false, "external": "mcp_state", "defaultPolicy": "observe" },
    { "id": "new_task", "category": "task/control", "mutatesWorkspace": "indirect", "executesCommands": "indirect", "external": "provider", "defaultPolicy": "approval_gate" },
    { "id": "plan_mode_respond", "category": "task/control", "mutatesWorkspace": false, "executesCommands": false, "external": "user_ui", "defaultPolicy": "allow_observe" },
    { "id": "act_mode_respond", "category": "task/control", "mutatesWorkspace": false, "executesCommands": false, "external": "user_ui", "defaultPolicy": "allow_observe" },
    { "id": "focus_chain", "category": "task/control", "mutatesWorkspace": false, "executesCommands": false, "external": false, "defaultPolicy": "quarantine_no_registered_handler" },
    { "id": "web_fetch", "category": "browser/web", "mutatesWorkspace": false, "executesCommands": false, "external": true, "defaultPolicy": "quarantine" },
    { "id": "web_search", "category": "browser/web", "mutatesWorkspace": false, "executesCommands": false, "external": true, "defaultPolicy": "quarantine" },
    { "id": "condense", "category": "context/condense", "mutatesWorkspace": false, "executesCommands": false, "external": "user_ui", "defaultPolicy": "approval_gate_snapshot" },
    { "id": "summarize_task", "category": "context/condense", "mutatesWorkspace": false, "executesCommands": false, "external": "hooks_possible", "defaultPolicy": "approval_gate_snapshot" },
    { "id": "report_bug", "category": "browser/web", "mutatesWorkspace": false, "executesCommands": false, "external": true, "defaultPolicy": "approval_gate" },
    { "id": "new_rule", "category": "skill/rule", "mutatesWorkspace": true, "executesCommands": false, "external": false, "defaultPolicy": "approval_gate_high_risk" },
    { "id": "apply_patch", "category": "write", "mutatesWorkspace": true, "executesCommands": false, "external": false, "defaultPolicy": "approval_gate" },
    { "id": "generate_explanation", "category": "read/browser-ish UI", "mutatesWorkspace": false, "executesCommands": false, "external": "provider_ui", "defaultPolicy": "quarantine" },
    { "id": "use_skill", "category": "skill/rule", "mutatesWorkspace": false, "executesCommands": false, "external": "remote_config_possible", "defaultPolicy": "allow_log_instructions" },
    { "id": "use_subagents", "category": "subagent", "mutatesWorkspace": "indirect_possible", "executesCommands": "indirect_possible", "external": "provider", "defaultPolicy": "quarantine" }
  ]
}
```

## 30. Appendix C — Candidate Gateway Request/Response Schema

```json
{
  "gatewayRequest": {
    "taskId": "string",
    "turnId": "string",
    "source": "xml|native|dynamic_mcp|dynamic_subagent",
    "rawToolName": "string",
    "normalizedToolId": "string",
    "callId": "string|null",
    "providerToolUseId": "string|null",
    "model": { "provider": "string", "id": "string" },
    "mode": "plan|act",
    "params": {},
    "clineContext": {
      "cwd": "string",
      "isSubagentExecution": false,
      "autoApprovalCandidate": false,
      "yoloMode": false,
      "strictPlanMode": true
    }
  }
}
```

```json
{
  "gatewayDecision": {
    "decision": "observe|allow|deny|require_user_approval|quarantine",
    "category": "read|write|execute|browser_web|mcp|subagent|skill_rule|task_control|completion|context_condense|unknown",
    "reason": "string",
    "policyId": "string",
    "normalizedParams": {},
    "requiredRuntimeChecks": ["path_exists", "clineignore", "checkpoint", "command_allowlist"],
    "audit": {
      "preStateHashes": [],
      "postStateRequired": true,
      "redactions": []
    }
  }
}
```

```json
{
  "gatewayResultLog": {
    "taskId": "string",
    "callId": "string",
    "normalizedToolId": "string",
    "startedAt": "iso-8601",
    "endedAt": "iso-8601",
    "approvedBy": "none|cline_auto|user|gateway_policy",
    "executionObserved": true,
    "resultKind": "text|tool_result|image|error|denied|unknown",
    "resultSummary": "string",
    "sideEffects": {
      "filesRead": [],
      "filesWritten": [],
      "commands": [],
      "network": [],
      "mcp": [],
      "subagents": []
    }
  }
}
```

## 31. Appendix D — Exact File Path Citations

- `src/shared/tools.ts`: canonical enum, default names, dynamic name registry, read-only list. [confirmed-source]
- `src/core/task/ToolExecutor.ts`: TaskConfig construction, handler registration, plan-mode restrictions, execution flow, result push, PostToolUse hook flow. [confirmed-source]
- `src/core/task/tools/ToolExecutorCoordinator.ts`: handler map, MCP native name normalization, dynamic subagent fallback. [confirmed-source]
- `src/core/task/tools/ToolValidator.ts`: required-param and `.clineignore` path helper. [confirmed-source]
- `src/core/task/tools/autoApprove.ts`: yolo/auto-approve decisions by tool category and path. [confirmed-source]
- `src/core/task/tools/handlers/ReadFileToolHandler.ts`: read-file params, line range behavior, approvals, file-content results. [confirmed-source]
- `src/core/task/tools/handlers/WriteToFileToolHandler.ts`: write/replace/new_rule shared mutation flow, approval, diff provider, cache/context updates. [confirmed-source]
- `src/core/task/tools/handlers/ApplyPatchHandler.ts`: custom patch parser/application, per-file approval/save/delete/move. [confirmed-source]
- `src/core/task/tools/handlers/ExecuteCommandToolHandler.ts`: command params, approval, timeouts, permissions, `.clineignore`, execution callback. [confirmed-source]
- `src/core/task/tools/handlers/UseMcpToolHandler.ts`: MCP tool approval, args parsing, callTool handling, result formatting. [confirmed-source]
- `src/core/task/tools/handlers/AccessMcpResourceHandler.ts`: MCP resource approval/readResource/result formatting. [confirmed-source]
- `src/core/task/tools/handlers/LoadMcpDocumentationHandler.ts`: MCP documentation loading. [confirmed-source]
- `src/core/task/tools/handlers/SubagentToolHandler.ts`: subagent approval, prompt collection, runner orchestration, result summary. [confirmed-source]
- `src/core/task/tools/subagent/AgentConfigLoader.ts`: YAML config discovery, watching, dynamic tool registration. [confirmed-source]
- `src/core/task/tools/subagent/SubagentToolName.ts`: dynamic subagent tool-name sanitization/max length. [confirmed-source]
- `src/core/task/tools/subagent/SubagentBuilder.ts`: default allowed tools, model override, system suffix. [confirmed-source]
- `src/core/task/tools/subagent/SubagentRunner.ts`: subagent conversation/tool execution loop and background command callback. [confirmed-source]
- `src/services/mcp/McpHub.ts`: MCP config watching, transports, tool/resource/prompt discovery, call/read methods. [confirmed-source]
- `src/shared/mcp.ts`: `CLINE_MCP_TOOL_IDENTIFIER`, MCP server/tool/resource/result types. [confirmed-source]
- `src/core/prompts/system-prompt/registry/ClineToolSet.ts`: prompt variant lookup, dynamic subagent specs, native tools, MCP native specs. [confirmed-source]
- `src/core/prompts/system-prompt/spec.ts`: provider-native tool schema converters. [confirmed-source]
- `src/core/prompts/system-prompt/tools/*.ts`: model-facing tool descriptions and params for registered system-prompt tools. [confirmed-source]
- `src/core/prompts/commands.ts`: command-only prompt definitions for condense, new_rule, report_bug, generate_explanation command guidance. [confirmed-source]
- `src/core/prompts/contextManagement.ts`: summarize_task compaction prompt. [confirmed-source]
- `src/core/assistant-message/parse-assistant-message.ts`: XML tool parser and dynamic tool-name lookup. [confirmed-source]
- `src/core/task/StreamResponseHandler.ts`: native tool-call delta accumulation and MCP native-name transformation. [confirmed-source]
- `src/core/task/index.ts`: streaming loop, native/XML tool processing, checkpoint gating before unsafe tools. [confirmed-source]
- `src/core/task/tools/utils/ToolResultUtils.ts`: result serialization to model/user content. [confirmed-source]
- `src/core/context/instructions/user-instructions/skills.ts`: skill discovery, toggles, content loading. [confirmed-source]
- `src/core/prompts/system-prompt/components/skills.ts`: system prompt skills section. [confirmed-source]
- `src/core/context/instructions/user-instructions/cline-rules.ts`: local/global/remote rule loading. [confirmed-source]
- `src/core/context/instructions/user-instructions/rule-helpers.ts`: rule scans/toggles/conditionals/create/delete helpers. [confirmed-source]
- `src/core/context/context-management/ContextManager.ts`: context truncation/optimization/history storage. [confirmed-source]
- `src/core/task/tools/handlers/CondenseHandler.ts`: condense acceptance and history truncation. [confirmed-source]
- `src/core/task/tools/handlers/SummarizeTaskHandler.ts`: summarize_task compaction and PreCompact hook. [confirmed-source]
- `src/core/task/tools/handlers/AttemptCompletionHandler.ts`: completion and optional command behavior. [confirmed-source]
- `src/core/task/tools/handlers/ReportBugHandler.ts`: GitHub issue URL flow. [confirmed-source]
- `src/core/api/transform/`: provider stream normalization. [confirmed-source]
- `src/core/api/providers/`: provider implementations including OpenAI/local/Ollama/LM Studio paths. [confirmed-source]
- `src/core/permissions/CommandPermissionController.ts`: command allow/deny and shell parsing. [confirmed-source]
- `src/core/ignore/ClineIgnoreController.ts`: `.clineignore` loading, file access and command validation. [confirmed-source]
- `src/core/hooks/`: PreToolUse, PostToolUse, and PreCompact hook infrastructure. [confirmed-source]

## Explicit Answers to the 20 Specific Questions

1. Where is the canonical built-in tool list? `src/shared/tools.ts`, enum `ClineDefaultTool`, exported `toolUseNames`. [confirmed-source]
2. Is it enough for a static gateway manifest? Yes for built-in IDs, no for dynamic MCP/subagent names or full policy effects. [source-derived]
3. What runtime mechanisms can add tool names? `setDynamicToolUseNames()` for subagents; native MCP tools are generated from live MCP servers; provider-native calls can carry encoded MCP names. [confirmed-source]
4. How does Cline map tool IDs to handlers? `ToolExecutor.registerToolHandlers()` iterates `toolUseNames`; `ToolExecutorCoordinator.toolHandlersMap` creates handlers; dynamic fallbacks normalize MCP/subagent names. [confirmed-source]
5. How are MCP tools represented? XML uses `use_mcp_tool` with server/tool/arguments; native uses `server.uid + "0mcp0" + tool.name`, later normalized to `use_mcp_tool`. [confirmed-source]
6. How are subagent tools represented? Generic `use_subagents` or dynamic `use_subagent_<sanitized>` names mapped back through `AgentConfigLoader`. [confirmed-source]
7. Which tools are read-only? Cline marks list/read/search/code-def/browser/ask/web_search/web_fetch/use_skill/use_subagents as `READ_ONLY_TOOLS` for checkpoint parallelism, but gateway should treat browser/web/subagents as external or indirect-risk, not pure read. [confirmed-source]
8. Which tools mutate files? `write_to_file`, `replace_in_file`, `apply_patch`, `new_rule`; `execute_command` and subagents can mutate indirectly. [confirmed-source]
9. Which tools execute commands? `execute_command`; `attempt_completion` can optionally run a command; subagents can use `execute_command` by default. [confirmed-source]
10. Which tools browse or call the network? `browser_action`, `web_fetch`, `web_search`, `report_bug`, MCP tools/resources, provider/subagent calls; command execution may also network. [source-derived]
11. Which tools are control-flow only? `ask_followup_question`, `new_task`, `plan_mode_respond`, `act_mode_respond`, `focus_chain` mostly control task/UI flow, though `new_task` can lead to indirect work. [source-derived]
12. Which tools should be approval-gated by default? write tools, execute_command, MCP, browser/web, subagents, condense/summarize, attempt_completion, report_bug, generate_explanation. [inferred]
13. Which tools should be blocked/quarantined by default? unknown names, dynamic MCP names, dynamic subagent names, execute/write/browser/web/MCP/subagent/generate_explanation during observe-only. [inferred]
14. How are invalid tool calls handled? Unknown coordinator handlers return unhandled; handler validation returns missing-param/tool-error messages and increments mistakes; malformed MCP JSON returns an invalid-argument tool error. [confirmed-source]
15. How are tool results returned to the model? `ToolResultUtils.pushToolResult()` appends text or `tool_result` blocks into `taskState.userMessageContent`, using provider tool-use IDs when available. [confirmed-source]
16. Can Cline prove tool execution occurred? It can record handler invocation and returned result, but cannot prove external side effects beyond callbacks/outputs for commands/MCP/browser/network. [inferred]
17. What can an external gateway prove better? Independent before/after file hashes, command sandbox logs, network/MCP policy decisions, URL allowlists, immutable audit logs, and cross-run drift checks. [inferred]
18. What parts are model-driven rather than deterministic? Tool selection, params, command risk flag, skill activation, subagent behavior, completion claims, condense summaries, and provider-native tool formatting quality. [source-derived]
19. What Cline files are the source of truth? See Section 22 and Appendix D. [confirmed-source]
20. What files must be watched for drift? See Section 23. [confirmed-source]
