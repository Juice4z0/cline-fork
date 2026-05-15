# 04-skills-rules-context-and-condense.md

Commit analyzed: `8bbd1ea0f1f2dc7093316767411de32c5922ca0c`.

## Skills

- `UseSkillToolHandler` validates `skill_name`, discovers enabled skills on demand, loads instructions, and returns them as active instructions to the model. [confirmed-source]
- Skills are discovered from project/global directories containing `SKILL.md`, and remote skills from remote config; frontmatter requires `name` and `description`, and disk skill names must match directory names. [confirmed-source]
- `getSkillsSection()` lists available skills in the system prompt and instructs the model to call `use_skill` when a request matches. [confirmed-source]
- Activation is model-driven, but loading is deterministic once a `skill_name` is selected. [source-derived]

## Rules

- `getGlobalClineRules()` combines global directory rules with remote global rules and formats them into instructions. [confirmed-source]
- `getLocalClineRules()` reads local `.clinerules` as a directory or legacy file, excluding workflows/hooks/skills directories from local rule scans. [confirmed-source]
- Rule helper functions synchronize toggles, evaluate YAML conditionals, and fail open by preserving raw malformed frontmatter content. [confirmed-source]
- `new_rule` is a write-class tool because it maps to `WriteToFileToolHandler` and creates/modifies rule files that can alter future model behavior. [confirmed-source]

## Context / Condense

- `CondenseHandler` asks the user about a model-provided summary; acceptance updates `conversationHistoryDeletedRange`, saves messages/history, and triggers standard truncation notice updates. [confirmed-source]
- `SummarizeTaskHandler` validates `context`, can run `PreCompact`, parses optional required files from the summary, reads bounded file content, and updates compaction state. [confirmed-source]
- `ContextManager` persists context-history updates and applies truncation/optimization based on token thresholds and file-read optimization. [confirmed-source]

Gateway policy: snapshot raw context and active rules/skills before any condense/summarize operation; log exact loaded skill/rule content identifiers. [inferred]
