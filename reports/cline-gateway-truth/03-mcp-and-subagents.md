# 03-mcp-and-subagents.md

Commit analyzed: `8bbd1ea0f1f2dc7093316767411de32c5922ca0c`.

## MCP

- `src/shared/mcp.ts` defines `CLINE_MCP_TOOL_IDENTIFIER = "0mcp0"` and the MCP server/tool/resource/result shapes. [confirmed-source]
- `McpHub` watches MCP settings, connects stdio/SSE/streamable HTTP transports, fetches tools/resources/resource templates/prompts, and records per-tool auto-approval. [confirmed-source]
- Native MCP tool specs are generated in `ClineToolSet.mcpToolToClineToolSpec()` from enabled MCP servers and named `server.uid + "0mcp0" + mcpTool.name`, with a 64-character cap. [confirmed-source]
- `StreamResponseHandler.ToolUseHandler` converts native MCP names back into `use_mcp_tool` params by splitting on `0mcp0` and resolving the server key through `McpHub.getMcpServerByKey()`. [confirmed-source]
- `UseMcpToolHandler` parses JSON arguments, asks or auto-approves, runs PreToolUse hook, calls `mcpHub.callTool`, displays notifications/responses, truncates text, and returns images only when the model supports them. [confirmed-source]
- `AccessMcpResourceHandler` validates `server_name`/`uri`, asks or auto-approves, runs PreToolUse hook, calls `mcpHub.readResource`, and returns text content. [confirmed-source]

Gateway policy: classify all MCP as external and side-effect-unknown; approve by server, tool/resource, schema, and argument policy. [inferred]

## Subagents

- `AgentConfigLoader` reads YAML configs from `~/Documents/Cline/Agents`, validates frontmatter/body, watches changes, and registers dynamic tool names through `setDynamicToolUseNames("subagent", names)`. [confirmed-source]
- `SubagentToolName` builds names with prefix `use_subagent_`, sanitized lowercase body, hash suffix for long names, and max length 64. [confirmed-source]
- `ClineToolSet.getDynamicSubagentToolSpecs()` replaces generic `use_subagents` native spec with per-agent dynamic tool specs when subagents are enabled and the current run is not a subagent run. [confirmed-source]
- `UseSubagentsToolHandler` approves the delegated run, emits status/usage messages, starts `SubagentRunner` instances, and summarizes results. [confirmed-source]
- `SubagentBuilder` defaults allowed tools to read/list/search/code-def/execute_command/use_skill/attempt_completion; configured tools can override but `attempt_completion` is always included. [confirmed-source]
- `SubagentRunner` executes allowed tools through a separate coordinator and uses background command execution with suppressed user interaction. [confirmed-source]

Gateway policy: quarantine subagents until config, allowed tools, model override, skills, prompts, and per-subagent tool calls are logged and approved. [inferred]
