# Pi Coding Agent — Tool & System Prompt Analysis

Source: `earendil-works/pi` (TypeScript monorepo, ~63k stars)

Analyzed for: understanding tool schemas, return contracts, and system prompt wiring — for use in custom harness design.

---

## Repository Structure

```
packages/
  coding-agent/   — main CLI, agent core, tools, system prompt
  agent/          — agent loop infrastructure
  ai/             — LLM provider abstraction layer
  tui/            — terminal UI components
```

Key files:
- `packages/coding-agent/src/core/tools/*.ts` — individual tool definitions
- `packages/coding-agent/src/core/system-prompt.ts` — prompt assembly
- `packages/coding-agent/src/core/tools/index.ts` — tool set configurations

---

## Tool Definitions

Each tool carries three distinct text payloads:
1. **`description`** — sent to the LLM as part of the JSON schema (tool-calling API level)
2. **`promptSnippet`** — one-liner used in the "Available tools:" list in the system prompt
3. **`promptGuidelines`** — array of behavioral rules injected into the "Guidelines:" section, only when the tool is active

---

### `read`

**File:** `packages/coding-agent/src/core/tools/read.ts`

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `path` | string | yes | Path to the file to read (relative or absolute) |
| `offset` | number | no | Line number to start reading from (1-indexed) |
| `limit` | number | no | Maximum number of lines to read |

**Returns:**
- Text files: raw content, truncated to 2000 lines or 512KB (whichever hits first). When truncated, appends: `"Use offset=N to continue"`.
- Images (jpg, png, gif, webp): a text annotation plus a base64 image attachment.

**API description:**
> Read the contents of a file. Supports text files and images (jpg, png, gif, webp). Images are sent as attachments. For text files, output is truncated to 2000 lines or 512KB (whichever is hit first). Use offset/limit for large files. When you need the full file, continue with offset until complete.

**Prompt snippet:** `"Read file contents"`

**Prompt guidelines:**
- `"Use read to examine files instead of cat or sed."`

---

### `bash`

**File:** `packages/coding-agent/src/core/tools/bash.ts`

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `command` | string | yes | Bash command to execute |
| `timeout` | number | no | Timeout in seconds — **no default, runs indefinitely if omitted** |

**Returns:**
- Combined stdout + stderr, truncated to last 2000 lines or 512KB.
- When truncated: full output is saved to a temp file; the file path is included in the returned text.

**API description:**
> Execute a bash command in the current working directory. Returns stdout and stderr. Output is truncated to last 2000 lines or 512KB (whichever is hit first). If truncated, full output is saved to a temp file. Optionally provide a timeout in seconds.

**Prompt snippet:** `"Execute bash commands (ls, grep, find, etc.)"`

**Prompt guidelines:** none

**Implementation note:** Timeout is intentionally omitted by default to support long-running build/test commands. Add harness-level guardrails if you need bounded execution.

---

### `edit`

**File:** `packages/coding-agent/src/core/tools/edit.ts`

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `path` | string | yes | Path to the file to edit (relative or absolute) |
| `edits` | array | yes | Array of `{ oldText: string, newText: string }` objects |

Each `edits` entry:
- `oldText`: must match a **unique, non-overlapping** region in the original file
- `newText`: replacement content

**Returns:**
- `"Successfully replaced N block(s) in <path>."`
- Details object containing: display diff, unified patch, and first changed line number.

**API description:**
> Edit a single file using exact text replacement. Every edits[].oldText must match a unique, non-overlapping region of the original file. If two changes affect the same block or nearby lines, merge them into one edit instead of emitting overlapping edits. Do not include large unchanged regions just to connect distant changes.

**Prompt snippet:** `"Make precise file edits with exact text replacement, including multiple disjoint edits in one call"`

**Prompt guidelines (4 rules — the most of any tool):**
1. `"Use edit for precise changes (edits[].oldText must match exactly)"`
2. `"When changing multiple separate locations in one file, use one edit call with multiple entries in edits[] instead of multiple edit calls"`
3. `"Each edits[].oldText is matched against the original file, not after earlier edits are applied. Do not emit overlapping or nested edits. Merge nearby changes into one edit."`
4. `"Keep edits[].oldText as small as possible while still being unique in the file. Do not pad with large unchanged regions."`

**Implementation note:** All `oldText` values are matched against the **original file state**, not sequentially. The model must not assume earlier edits in the same call have been applied when writing subsequent `oldText` values.

---

### `write`

**File:** `packages/coding-agent/src/core/tools/write.ts`

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| `path` | string | yes | Path to the file to write (relative or absolute) |
| `content` | string | yes | Full content to write to the file |

**Returns:**
- `"Successfully wrote N bytes to <path>"`
- Automatically creates any missing parent directories.

**API description:**
> Write content to a file. Creates the file if it doesn't exist, overwrites if it does. Automatically creates parent directories.

**Prompt snippet:** `"Create or overwrite files"`

**Prompt guidelines:**
- `"Use write only for new files or complete rewrites."`

---

### `grep`

**File:** `packages/coding-agent/src/core/tools/grep.ts`

**Parameters:**

| Name | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `pattern` | string | yes | — | Search pattern (regex or literal string) |
| `path` | string | no | cwd | Directory or file to search |
| `glob` | string | no | — | Filter files by glob, e.g. `*.ts` or `**/*.spec.ts` |
| `ignoreCase` | boolean | no | false | Case-insensitive search |
| `literal` | boolean | no | false | Treat pattern as literal string instead of regex |
| `context` | number | no | 0 | Lines to show before and after each match |
| `limit` | number | no | 100 | Maximum matches to return |

**Returns:**
- Matching lines with file paths and line numbers.
- Truncated to 100 matches or 512KB. Long lines truncated to a max character limit.
- Backed by `ripgrep` (`rg`). Respects `.gitignore`.

**API description:**
> Search file contents for a pattern. Returns matching lines with file paths and line numbers. Respects .gitignore. Output is truncated to 100 matches or 512KB (whichever is hit first). Long lines are truncated to [GREP_MAX_LINE_LENGTH] chars.

**Prompt snippet:** `"Search file contents for patterns (respects .gitignore)"`

**Prompt guidelines:** none

---

### `find`

**File:** `packages/coding-agent/src/core/tools/find.ts`

**Parameters:**

| Name | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `pattern` | string | yes | — | Glob pattern, e.g. `*.ts`, `**/*.json`, `src/**/*.spec.ts` |
| `path` | string | no | cwd | Directory to search in |
| `limit` | number | no | 1000 | Maximum number of results |

**Returns:**
- Matching file paths relative to the search directory.
- Truncated to 1000 results or 512KB.
- Backed by `fd`. Respects `.gitignore`.

**API description:**
> Search for files by glob pattern. Returns matching file paths relative to the search directory. Respects .gitignore. Output is truncated to 1000 results or 512KB (whichever is hit first).

**Prompt snippet:** `"Find files by glob pattern (respects .gitignore)"`

**Prompt guidelines:** none

---

### `ls`

**File:** `packages/coding-agent/src/core/tools/ls.ts`

**Parameters:**

| Name | Type | Required | Default | Description |
|------|------|----------|---------|-------------|
| `path` | string | no | cwd | Directory to list |
| `limit` | number | no | 500 | Maximum entries to return |

**Returns:**
- Alphabetically sorted directory entries. Directories suffixed with `/`. Dotfiles included.
- Truncated to 500 entries or 512KB.

**API description:**
> List directory contents. Returns entries sorted alphabetically, with '/' suffix for directories. Includes dotfiles. Output is truncated to 500 entries or 512KB (whichever is hit first).

**Prompt snippet:** `"List directory contents"`

**Prompt guidelines:** none

---

## Tool Set Configurations

Three named configurations exist in `packages/coding-agent/src/core/tools/index.ts`:

| Configuration | Tools included | Use case |
|---|---|---|
| `createCodingToolDefinitions` (default) | `read`, `bash`, `edit`, `write` | Full coding — read and mutate |
| `createReadOnlyToolDefinitions` | `read`, `grep`, `find`, `ls` | Safe exploration, no mutations |
| `createAllToolDefinitions` | all seven | Maximum capability |

**Implementation note:** The read-only set replaces `bash` with dedicated `grep`/`find`/`ls` tools, trading flexibility for safety and predictability.

---

## System Prompt — Structure & Wiring

**File:** `packages/coding-agent/src/core/system-prompt.ts`  
**Entry point:** `buildSystemPrompt(tools, options)`

### Full Prompt Structure

```
You are an expert coding assistant operating inside pi, a coding agent harness.
You help users by reading files, executing commands, editing code, and writing new files.

Available tools:
- read: Read file contents
- bash: Execute bash commands (ls, grep, find, etc.)
- edit: Make precise file edits with exact text replacement, including multiple disjoint edits in one call
- write: Create or overwrite files
[...one line per active tool, using each tool's promptSnippet]

In addition to the tools above, you may have access to other custom tools depending on the project.

Guidelines:
- Be concise in your responses
- Show file paths clearly when working with files
[...base guidelines always present]
- Use read to examine files instead of cat or sed.
[...per-tool guidelines, only injected when that tool is active]

<project_context>
[contents of CLAUDE.md / AGENTS.md if present]
</project_context>

<skills>
[contents of SKILL.md files — only injected when `read` tool is active]
</skills>

Current date: YYYY-MM-DD
Current working directory: /path/to/cwd
```

---

### How Each Section Is Assembled

#### Tool list section

The "Available tools:" block is built by iterating the active tool set and reading each tool's `promptSnippet`. A tool only appears in this list if it has a snippet — this acts as a visibility filter. A tool can be registered in the agent but hidden from the model by omitting its snippet.

#### "Custom tools" notice

The line `"In addition to the tools above, you may have access to other custom tools depending on the project."` is always appended after the tool list. This explicitly accommodates MCP-provided or extension-provided tools without confusing the model about what's available.

#### Guidelines section

Guidelines are assembled from three sources, in order:

1. **Base guidelines** — always present, regardless of tool set:
   - `"Be concise in your responses"`
   - `"Show file paths clearly when working with files"`

2. **Bash-fallback guideline** — injected only when `bash` is active but none of `grep`/`find`/`ls` are:
   - `"Use bash for file operations like ls, rg, find"`

3. **Per-tool guidelines** — each tool's `promptGuidelines` array is injected if and only if that tool is in the active tool set. This means the read-only configuration never injects edit-specific rules, and the default coding configuration never injects the bash-fallback rule (since `bash` would co-exist with read-only exploration tools).

#### Context files

After the guidelines block, `buildSystemPrompt` appends:
- A `<project_context>` XML block containing any loaded `CLAUDE.md` or `AGENTS.md` files found in the working directory tree.
- A `<skills>` XML block with the contents of any `SKILL.md` files — **only when `read` is present** in the active tool set, since skills are executed by having the agent call `read` on the skill file.

#### Metadata footer

The prompt closes with:
- `Current date: YYYY-MM-DD`
- `Current working directory: /absolute/path`

#### Pi self-documentation routing

The default prompt also includes a routing block telling the model where to find pi's own documentation files (`docs/themes.md`, `docs/skills.md`, etc.) and instructing it to consult them only when the user is asking about pi itself — not for general coding tasks.

---

## Key Design Patterns

### 1. Three-layer tool text separation

Each tool owns its own description (API schema), prompt snippet (one-liner), and prompt guidelines (behavioral rules). Nothing about tools is hard-coded in the prompt assembly logic — adding a new tool means adding these three fields to the tool definition file, not editing the prompt builder.

### 2. Dynamic, composition-safe guidelines

Guidelines are never duplicated or conflated across tool sets. When a tool is absent, its guidelines are absent too. This prevents confusing the model with rules about tools it can't use (e.g., `oldText` semantics in a read-only session).

### 3. Actionable truncation on every tool

No tool silently truncates. Every tool appends an explicit continuation instruction when output is cut:
- `read`: `"Use offset=N to continue"`
- `bash`: path to temp file with full output
- `grep`/`find`/`ls`: count of omitted results

This pattern prevents the model from treating truncated output as complete.

### 4. `edit` gets the most prompt investment

`edit` has four guidelines — more than all other tools combined. This reflects the asymmetric cost of model errors: a wrong `bash` command can be re-run, but a bad `edit` corrupts the file. The guidelines specifically address the failure modes most likely to occur: non-exact match, sequential application assumption, overlapping edits, and unnecessary context padding.

### 5. Skills are gated on `read`

The `<skills>` section is only injected when `read` is in the active tool set. This is a clean runtime dependency: the agent executes skills by calling `read` on the SKILL.md file, so making skills visible without `read` would be misleading.

### 6. `bash` timeout is opt-in

No default timeout on `bash`. This is a deliberate choice to support long-running operations (builds, tests, installs). If your harness needs bounded execution, you must enforce this at the harness level, not rely on the tool's default.

### 7. MCP/extension tools are first-class

The "custom tools" notice in the prompt (`"you may have access to other custom tools depending on the project"`) means the model is never surprised by tools appearing outside the listed set. This is the correct pattern for any harness that supports plugins or MCP servers.
