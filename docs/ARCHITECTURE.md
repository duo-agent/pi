# Pi Architecture

This document explains how Pi is put together: the packages in this monorepo, how a request flows from an interface through the agent loop to a model provider and back, how sessions and context are stored, and where extensions, tools, durable execution, and remote environments fit in.

It is based on the repository's documentation and source code at the time of writing. Treat it as a map of the current implementation; for exact APIs and flags, the source files and package documentation linked throughout remain authoritative. A Simplified Chinese version is at [ARCHITECTURE.zh-CN.md](ARCHITECTURE.zh-CN.md).

## 1. What Pi is

Pi is a minimal, extensible agent harness. At its center it coordinates four things:

- **model requests** through a provider-independent layer,
- **tool execution** in the local process or through integrated tool sources,
- **context assembly** from a session's active branch plus instructions, tools, and resources,
- **session storage** as a tree of messages and events.

The main product is the Pi coding-agent CLI (`@earendil-works/pi-coding-agent`), but the repository is a platform. The same agent and session machinery is exposed through an interactive terminal UI, print mode, a JSON event stream, an RPC subprocess protocol, and a TypeScript SDK. Around it sit reusable packages for model access, terminal rendering, MCP, sandboxed code execution, durable agent state, cross-process objects, and remote execution.

![Pi architecture overview](architecture/overview.svg)

*Figure 1. The main layers: interfaces, the coding agent, the agent core, capability packages, and the optional durable platform. `pi-schema` and `pi-telemetry` are shared foundations across the stack.*

### Design principles visible in the code

1. **Minimal core, customization through resources.** Extensions, skills, prompt templates, themes, and Pi packages add behavior. Pi deliberately does not ship sub-agents or a plan mode; those are extensions or packages.
2. **One agent path for every interface.** Interactive, print, JSON, RPC, and SDK modes differ in how they accept input and present events, not in the session or agent loop underneath.
3. **Sessions are trees, context is a projection.** Branches are never erased when you navigate away, and compaction changes what the next request sees without deleting original entries.
4. **Providers are isolated behind `pi-ai`.** The agent works with `AgentMessage` values and converts them to provider-compatible messages only at the LLM boundary.
5. **Execution is local and permission-transparent.** Pi has no built-in permission system. Tools run with the OS permissions of the Pi process, and extensions run in that same process. Trust decisions and external sandboxes provide the boundary.
6. **Durability is a separate layer.** The CLI can run with local JSONL sessions; applications that need crash-safe tasks, multi-process state, and remote execution build on Durable, Chord, and `pi-env`.

## 2. Workspace packages and dependencies

The dependency graph follows the root build order in the root `package.json`: `telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent`.

![Workspace packages and dependencies](architecture/package-map.svg)

*Figure 2. Runtime workspace relationships derived from each package's `package.json`. `pi-tui` has no internal package dependency even though it is built after `chord` in the root order. Test-only `devDependencies` (for example `pi-evals` depending on `pi-ai` and `pi-coding-agent`) are omitted.*

| Package | Role | Key source | Workspace dependencies (runtime) |
|---|---|---|---|
| `@earendil-works/pi-schema` | JSON Schema validation without `eval` (drafts 2020-12 and 7, compiled to plain closures) plus schema builders | `packages/schema/src` | none |
| `@earendil-works/pi-telemetry` | Vendor-neutral spans, metrics, no-op and in-memory adapters, conformance utilities | `packages/telemetry/src` | none |
| `@earendil-works/pi-ai` | Unified multi-provider LLM API: provider factories, model catalog, auth, streaming, tool calling, reasoning, images, classifiers, cost/usage telemetry | `packages/ai/src` (`api/`, `auth/`, `providers/`, `compat/`) | schema, telemetry |
| `@earendil-works/pi-agent-core` | Stateful agent runtime: agent loop, event stream, transport abstraction, attachments, context transformation | `packages/agent/src` (`agent.ts`, `agent-loop.ts`, `stream-fn.ts`, `proxy.ts`, `types.ts`) | ai, schema |
| `@earendil-works/pi-tui` | Terminal UI library with differential rendering, components, editor, keybindings, terminal images, alt/main screens, colors | `packages/tui/src` | none |
| `@earendil-works/pi-mcp` | Standalone Model Context Protocol client: transports, protocol, OAuth, config schemas, result limits | `packages/mcp/src` | schema |
| `@earendil-works/pi-codemode` | Sandboxed JavaScript execution (QuickJS-WASI) whose only capability is calling injected tools | `packages/codemode/src` | none (external `quickjs-wasi`) |
| `@earendil-works/pi-coding-agent` | Pi CLI and SDK: sessions, tools, modes, extensions, resources, package manager | `packages/coding-agent/src` | agent-core, ai, codemode, mcp, schema, tui |
| `@earendil-works/chord` | Cross-process object runtime: contracts, facets/hosts, references, documents, store, links, jobs, HTTP/workers, web and terminal surfaces, hot reload | `packages/chord/src` | schema, telemetry |
| `@earendil-works/pi-durable` | Durable conversation, task, and document runtime for agents, built on Chord document state and `pi-ai` | `packages/durable/src` (`harness/`, `session/`, `storage/`, `tools/`, `env/`, `codemode/`) | chord, ai, codemode, schema, telemetry |
| `@earendil-works/pi-env` | SSH-deployed daemon and `ExecutionEnv` client for remote files, processes, terminals, and watches | `packages/env/src` | chord, durable |
| `@earendil-works/pi-evals` | Evaluation runner: paired comparisons, isolation, protocol planning, reporting | `packages/evals/src` | none at runtime (dev: ai, coding-agent) |

The table lists dependencies on workspace packages under `packages/`. Some manifests also depend on `@earendil-works/pi-images`, which is not under `packages/` in this checkout.

The `apps/` directory contains higher-level products: `apps/p2` (an older Pi app) and `apps/p4` (Pi Roam: one Pi per person, with a server, one worker process per session, and a page), plus desktop shells in `apps/p2-mac`, `apps/p4-mac`, and `apps/p4-windows`. Both p2 and p4 depend on Chord, Durable, and the capability packages rather than reimplementing the runtime.

## 3. Interfaces and the coding-agent runtime

### 3.1 Entry points

`packages/coding-agent/src` is organized around `cli.ts`, `main.ts`, and `rpc-entry.ts`, with the runtime under `core/`, user-facing modes under `modes/`, bundled integration extensions under `extensions/`, and utility code under `utils/`. The SDK entry point is `core/sdk.ts` (`createAgentSession()`).

| Interface | How it is selected | Process model | Output |
|---|---|---|---|
| Interactive TUI | Default when stdin/stdout are terminals | In process | Rendered session and agent events in `pi-tui` |
| Print mode | `--print` (or redirected streams without JSON/RPC) | In process | Final response text |
| JSON mode | `--mode json` | In process | Agent events as JSONL |
| RPC mode | `--mode rpc` | Long-lived subprocess | JSONL commands on stdin; responses, events, and extension UI records on stdout |
| TypeScript SDK | `createAgentSession()` in Node.js or Bun | In consuming process | Direct methods and an event subscription |

`modes/interactive/` holds the TUI renderer, viewport, components, themes, and session sharing; `modes/rpc/` holds the RPC server, client, and JSONL framing; `modes/json-event.ts` and `modes/print-mode.ts` handle the other outputs.

### 3.2 AgentSession and SessionManager

`AgentSession` (`core/agent-session.ts`) owns one conversation. It holds the current model and thinking level, active tools, queued messages, compaction state, and the extension runtime. It exposes methods to prompt the agent, switch models, change tools, navigate or fork sessions, subscribe to events, and dispose resources.

`SessionManager` (`core/session-manager.ts`) owns the persisted or in-memory entry tree and the active leaf. It handles loading and saving JSONL sessions, creating branches, forking or cloning, and projecting the active branch into messages. A session records its working directory; tools, `@path` references, project configuration, and context files resolve from that directory.

### 3.3 Built-in tools

Built-in coding tools live in `core/tools/`: `read`, `bash` and `powershell`, `edit`, `write`, `ls`, `find`, and `grep`. Tool definitions, argument schemas, result rendering, truncation, and file-mutation serialization are implemented beside them. Tools can be added or replaced by extensions, exposed through MCP servers, or invoked from sandboxed code mode. Enabled tools execute with the Pi process's OS permissions.

### 3.4 Context assembly

Before each model request, `AgentSession` assembles:

- **System prompt**: base instructions from `core/system-prompt.ts` plus discovered context files (for example `AGENTS.md`) and extension additions.
- **Conversation history**: session entries on the active branch converted to model-compatible user, assistant, and tool-result messages, with compaction applied.
- **Tools**: definitions for the currently available tools, including extension and MCP tools.
- **Skill descriptions**: name and description of available skills; full skill instructions are loaded only when the task calls for them.
- **Message content**: user input after prompt-template expansion, selected files, images, pasted text, and command or shell output.

Extensions can observe and transform context during this stage. The lower-level agent core exposes the final boundary as `transformContext()` (optional pruning or injection of `AgentMessage` values) followed by `convertToLlm()` (required filtering/conversion to LLM messages).

![One request through Pi](architecture/request-flow.svg)

*Figure 3. A request from interface to provider and back. Tools execute on the local side (or through MCP/code mode), results are recorded on the active branch, and session/agent events flow back to whichever interface started the run.*

## 4. The agent loop

The provider-independent loop lives in `packages/agent/src/agent-loop.ts` and is wrapped by the stateful `Agent` class in `packages/agent/src/agent.ts`. The loop works with `AgentMessage` throughout and transforms to provider `Message[]` only at the LLM call boundary.

A run proceeds as follows:

1. A submitted message (or queued steering/follow-up message) is added to the active branch. Tool changes are declared to the model before the next request.
2. Pi builds a model request from the system prompt, active branch, available tools, and model settings, then sends it through the selected provider.
3. The provider streams an assistant response containing text, thinking, and possibly tool calls. Pi records the response; `message_update` events stream partial content to the interface while it arrives.
4. Pi executes each tool call (with before/after hooks and extension handlers) and records each tool result as a tool-result message. That completes one **turn**.
5. If tool results or queued messages require another model request, Pi starts another turn. Otherwise the **run** ends.

Queue behavior is explicit in the loop:

- **Steering messages** enter after the current assistant turn.
- **Follow-up messages** enter after the agent has finished its pending work.
- **Abort** stops the current run and returns queued messages to the editor.

![The agent loop: turns and runs](architecture/agent-loop.svg)

*Figure 4. A run is made of turns. Each turn is one assistant response and, if requested, its tool calls and results. Another turn starts when tool results or queued work require another model request.*

The loop emits a stable event vocabulary consumed by every interface: `agent_start` / `agent_end`, `turn_start` / `turn_end`, `message_start` / `message_update` / `message_end`, and `tool_execution_start` / `tool_execution_update` / `tool_execution_end`. Transports are abstracted behind `StreamFn`; `stream-fn.ts` provides the default, and `proxy.ts` provides a proxy stream function for apps that route LLM calls through a server managing auth and provider access.

## 5. Sessions, branching, and compaction

Persistent sessions are JSONL files. Each entry is one JSON object with an `id`, a parent reference, a type, and its payload. Messages, tool calls and results, model changes, compactions, and other events all become tree entries. The **current entry** (leaf) identifies the active branch; the branch ending there supplies history for the next model request.

Key operations:

- **Continue from an earlier entry** creates another branch in the same file; the abandoned branch remains in the tree.
- **Fork / clone** copies selected history into a new session file with a new ID.
- **Model context reconstruction** walks the active branch and converts entries into model messages. It is a projection of the tree, not a mutation of it.
- **Compaction** inserts a summary entry. In subsequent requests the summary replaces older messages; the original entries stay in the session tree. Auto-compaction triggers when `contextTokens > contextWindow - reserveTokens` (default reserve: 16384 tokens, configurable in settings), and `/compact` can trigger it manually.
- **Branch summarization** runs on `/tree` navigation to preserve context when switching to another branch.
- **Session persistence** is on by default; `--no-session` disables saving, `--continue` resumes the most recent session for the current directory, and `--resume` opens the picker.

![Sessions: tree in storage, branch in the model](architecture/session-tree.svg)

*Figure 5. Storage keeps the whole entry tree. The model sees a projection of the active branch with compaction applied; older entries remain available for navigation and branching.*

Compaction and session details live in `core/compaction/` (`compaction.ts`, `branch-summarization.ts`, `utils.ts`) and `core/session-manager.ts`. The persisted record format is documented in `packages/coding-agent/docs/session-format.md`, and compaction behavior in `packages/coding-agent/docs/compaction.md`.

## 6. Extensions, skills, templates, themes, and packages

Pi's extension model is resource-based. These resources can be auto-discovered from user or project locations, passed on the command line, or distributed together as a Pi package.

| Resource | Form | How it participates |
|---|---|---|
| **Extensions** | TypeScript modules loaded into the Pi process | Register tools, commands, shortcuts, providers, MCP servers, event handlers, renderers, and terminal UI; subscribe to lifecycle events; intercept or modify tool calls, inject context, customize compaction; persist extension state with `appendEntry()` |
| **Skills** | Directory with `SKILL.md` (Agent Skills specification) plus optional scripts, references, assets | Pi advertises each skill's name and description; the model loads full instructions on demand. Skills suit workflows that need more context than a prompt template but no new executable integration |
| **Prompt templates** | Reusable message text | Expand editor input before it becomes a user message |
| **Themes** | Terminal color definitions | Style the interactive TUI |
| **Pi packages** | npm package, git repository, or local directory | Distribute extensions, skills, templates, and themes as one unit via `pi install`; resource paths can be conventional directories or declared under the `pi` key in `package.json` |

Extensions are powerful because they run in-process: they can inspect prompts, tool calls, files, credentials, and session history. Auto-discovered extensions in `~/.pi/agent/extensions/` or `.pi/extensions/` can be hot-reloaded with `/reload`; `pi -e ./path.ts` is intended for quick tests. Project packages and project extensions load only after project trust is granted.

The extension runtime and hook types live in `core/extensions/`; resource discovery and loading are in `core/resource-loader.ts`, `core/skills.ts`, `core/prompt-templates.ts`, and `core/package-manager.ts`.

## 7. Model and provider layer: `pi-ai`

`packages/ai` isolates everything provider-specific. Its public surface includes:

- **Provider factories and built-in providers** for OpenAI, Anthropic, Google, Amazon Bedrock, and others, with compatibility shims in `src/compat/` and provider implementations in `src/providers/`.
- **Model catalog and discovery**: static generated model data, provider model queries, model stores, and dynamic/remote catalog providers.
- **Authentication**: auth resolution order, OAuth flows, environment API keys, credential stores, and client identity/attribution headers.
- **Streaming and tool calling**: unified `stream` / `complete` APIs, event streams for text, thinking, and tool-call deltas, partial JSON accumulation, argument validation, and abort handling.
- **Reasoning and multimodal support**: thinking/reasoning levels and budgets, image input, image generation, and classifier catalogs.
- **Usage and telemetry**: token counting, cost tracking, cache statistics, and tracing hooks through `pi-telemetry`.

The agent loop does not know provider wire formats. It passes model settings, tool declarations, and converted messages into a `StreamFn`; `pi-ai` handles the provider-specific call and normalizes the streamed response back into Pi message and event types.

## 8. Tool ecosystems: MCP and code mode

**MCP (`pi-mcp`).** A standalone Model Context Protocol client usable by Pi and other applications. It implements protocol types, transports, OAuth and auth providers, config and input/output schemas, result content mapping, naming, and output limits. In Pi, MCP servers extend the tool/resource surface without embedding provider-specific logic into the core; MCP servers may be spawned as external processes or connected to remote endpoints.

**Code mode (`pi-codemode`).** A sandboxed JavaScript runtime built on QuickJS-WASI. A script's only capability is calling tools injected by the host; it does not get ambient filesystem or network access from the host process. The package includes discovery and ranking of available tools, runtime and portable adapters, declaration/source handling, and a Cloudflare adapter. Both `coding-agent` and `durable` use it to let models call tools from generated JavaScript. This sandbox restricts the script's capabilities; it is not a substitute for OS-level isolation of the whole Pi process.

## 9. Durable execution, Chord, and remote environments

### 9.1 `pi-durable`

Durable is an optional agent runtime for applications that need conversations and work to survive crashes and restarts. It is labeled experimental: its API changes between releases. Its core model (from the package README and `src/`):

- **Harness**: one open storage plus the machinery that runs agents on it. All changes pass through atomic commits, and nothing is shown before its commit is stored.
- **Conversation**: a transcript; `root()` returns the root conversation and more conversations can be forked.
- **Entry**: one immutable transcript record, such as `pi.user`, `pi.assistant`, `pi.tool-result`, `pi.system`, `pi.reset`, or an application-defined kind. The model sees entries from the newest reset onward.
- **Commit**: an atomic write that can append entries, edit documents, and create tasks together.
- **Document**: typed JSON state stored beside the transcript (for example `pi.agent` for model/tool choices, `pi.provider` for provider session identity, `pi.live` for running work, `pi.inbox` for queued submissions, `pi.usage` for spend).
- **Task**: a durable state machine that checkpoints every step so a restarted process resumes from the last checkpoint. Built-in tasks include `pi.generation` (model call; owns `pi.tool` tasks for tool calls; waits for them; hands off to the next generation). A task can sleep until a time or a signal without holding an invocation while it waits, and applications can define child tasks, task graphs, hooks, and extensions.
- **Submission**: user input or an entry handed to a conversation that can be awaited; `requestId` makes retries idempotent.
- **Storage**: JSONL and SQLite backends (plus in-memory and other adapters under `src/storage/`). Reopening storage and calling `resume()` (or submitting or waiting) resumes unfinished work; a `readOnly` open serves viewers without recovering or writing.

One answered input maps to entries and tasks roughly as:

```text
submit(input) → pi.user
  pi.generation → pi.system (if prompt/tools changed), pi.assistant (tool calls)
    pi.tool × n → pi.tool-result × n   (owned by the generation)
  pi.generation → pi.assistant (final answer) → submission done
```

Durable uses `pi-ai` for model access, Chord for document state, `pi-codemode` for code mode, and `pi-telemetry` for spans and metrics.

### 9.2 `chord`

Chord is the object runtime underneath Durable and the apps. It models an application as **objects** that live across processes (server, workers, browser tabs) and keep running while their plugins reload:

- **Contracts** define an object type's name, selecting params, host, members, and version, using `pi-schema` builders.
- **Facets and hosts**: a facet declares the types a plugin serves and its registry contributions; a host activates objects and owns their lifetime. Factories declare implementations.
- **References** are what callers hold: live handles that hydrate on `get` and work the same locally or across links.
- **Documents, derives, and jobs** hold named JSON state, computed values, and owned work that outlives the call that started it.
- **Store** provides typed tables, transactions, live queries, migrations, and import/export.
- **Links and remote objects** carry calls and state between hosts; every call carries a principal, and objects can be keyed per principal.
- **Reload** swaps plugin code host by host while data, connections, and running work survive where possible.
- **Surfaces** provide HTTP handlers, workers, browser/web and React bindings, and a terminal surface.

### 9.3 `pi-env`

`pi-env` provides remote execution environments for Durable. A small daemon is deployed over SSH and paired with an `ExecutionEnv` client. Its modules cover connections, daemon commands, HTTP, local/remote paths, file search and listing, processes, terminals, watches, and SSH setup. The docs in `packages/env/docs/` define the agent-facing behavior, HTTP surface, path conventions, wire protocol, and Durable-compatible semantics.

### 9.4 Pi Roam and apps

`apps/p4` is Pi Roam: "one Pi per person", with a server on the person's machine, one worker process per session, and a React page for desktop and phone. A plugin runs as facets on three hosts: the server (`server.ts`), a session's worker (`worker.ts`), and the page (`web.tsx`). Pi Roam builds on Chord, Durable, `pi-env`, and the capability packages; the shared "things" model, workspaces, grants, and sessions are layered above them. `apps/p2` is the earlier Pi app and follows the same Chord + Durable stack. Desktop shells wrap these apps on macOS and Windows.

![The durable platform: Durable on Chord, with remote env](architecture/durable-stack.svg)

*Figure 6. Durable owns conversations, commits, durable tasks, and storage; Chord provides the cross-process object runtime and store beneath it; `pi-env` adds remote execution environments. The CLI uses local JSONL sessions directly, while p2 and Pi Roam build on the durable stack.*

## 10. Trust, permissions, and isolation

Pi's security model is intentionally small and explicit:

1. **Project trust comes first.** Pi resolves project trust before loading project settings and project resources (extensions, skills, packages, and so on). After the trust decision and project-resource loading, it loads context files such as `AGENTS.md` (related names such as `AGENTS.override.md` and `CLAUDE.md` are also recognized).
2. **Tools run with the OS user's permissions.** Pi does not include a built-in permission system for restricting filesystem, process, network, or credential access. `bash`/`powershell`, file edits, and other enabled tools run with the permissions of the invoking OS user; permission gates can be added by extensions, not by the core.
3. **Extensions execute inside the Pi process.** They have the same OS permissions and can inspect prompts, tool calls, files, credentials, and session history. Load extensions and packages only from sources you trust.
4. **MCP servers and packages add code paths.** MCP servers may be spawned processes or remote services; packages can ship extension code and skills that instruct the model to run programs.
5. **Isolation is external or scoped.** For a stronger boundary, either run the whole Pi process in a container or OS sandbox (for example plain Docker, Docker Sandboxes, or OpenShell), or delegate built-in tools and `!` commands to a sandbox such as the Gondolin extension's local Linux micro-VM while Pi and provider auth stay on the host. Code mode's QuickJS-WASI runtime restricts a generated script to injected tools, but the rest of the Pi process still has the user's OS permissions.
6. **Model data leaves the process.** The provider receives whatever context assembly sends (system prompt, selected branch messages, tool definitions, attachments), subject to the chosen provider's data practices.

![Pi trust and permission boundaries](architecture/trust-boundaries.svg)

*Figure 7. The trust decision happens before project resources load. Enabled tools and extensions then share the Pi process's OS permissions; sandboxing and code mode narrow what code can do.*

See `packages/coding-agent/docs/security.md` and `packages/coding-agent/docs/containerization.md` for the detailed guidance.

## 11. Where to change what

| If you want to… | Start here |
|---|---|
| Add or change a model provider, auth flow, or streaming format | `packages/ai/src/providers/`, `packages/ai/src/auth/`, `packages/ai/src/api/` |
| Change the agent loop, event types, or transport abstraction | `packages/agent/src/agent-loop.ts`, `agent.ts`, `types.ts`, `stream-fn.ts` |
| Add or change a built-in coding tool | `packages/coding-agent/src/core/tools/` |
| Change an interface, output format, or protocol | `packages/coding-agent/src/modes/` (`interactive/`, `rpc/`, `json-event.ts`, `print-mode.ts`) |
| Change session persistence, branching, or compaction | `packages/coding-agent/src/core/session-manager.ts`, `core/compaction/` |
| Change context files, system prompt construction, or skills loading | `packages/coding-agent/src/core/system-prompt.ts`, `resource-loader.ts`, `skills.ts`, `prompt-templates.ts` |
| Add extension hooks, tools, commands, or UI APIs | `packages/coding-agent/src/core/extensions/`, `extensions.md` |
| Change terminal rendering or components | `packages/tui/src/` |
| Add MCP client behavior | `packages/mcp/src/` |
| Change sandboxed JavaScript tool calling | `packages/codemode/src/` |
| Change durable conversations, tasks, or storage | `packages/durable/src/harness/`, `session/`, `storage/`, `tasks.ts` |
| Change cross-process objects, store, links, or plugins | `packages/chord/src/` and `packages/chord/docs/design.md` |
| Change remote execution or SSH behavior | `packages/env/src/` and `packages/env/docs/` |
| Change evaluation harnesses and reporting | `packages/evals/src/` |
| Change Pi Roam or p2 behavior | `apps/p4/docs/README.md`, `apps/p2/README.md` |

For code changes, run `npm run check` at the repository root before committing. Documentation-only changes do not require the code check, but keep links and diagram paths valid relative to the repository root.

## 12. Further reading

- [How Pi Works](../packages/coding-agent/docs/how-pi-works.md): concise official overview of sessions, agent loop, context, interfaces, extensions, and trust.
- [Sessions and Context](../packages/coding-agent/docs/sessions.md), [Session Format](../packages/coding-agent/docs/session-format.md), [Compaction Reference](../packages/coding-agent/docs/compaction.md)
- [Extensions](../packages/coding-agent/docs/extensions.md), [Skills](../packages/coding-agent/docs/skills.md), [Prompt Templates](../packages/coding-agent/docs/prompt-templates.md), [Pi Packages](../packages/coding-agent/docs/packages.md)
- [CLI](../packages/coding-agent/docs/cli.md), [RPC](../packages/coding-agent/docs/rpc.md), [SDK](../packages/coding-agent/docs/sdk.md), [JSON Event Stream](../packages/coding-agent/docs/json.md)
- [Security](../packages/coding-agent/docs/security.md), [Containerization](../packages/coding-agent/docs/containerization.md)
- Package READMEs: [pi-ai](../packages/ai/README.md), [pi-agent-core](../packages/agent/README.md), [pi-durable](../packages/durable/README.md), [chord](../packages/chord/README.md), [pi-tui](../packages/tui/README.md)
- [Chord design](../packages/chord/docs/design.md), [Durable spec](../packages/durable/docs/spec.md), [`pi-env` docs](../packages/env/docs/protocol.md)
- [Pi Roam: start here](../apps/p4/docs/README.md)
- [README](../README.md)

A Simplified Chinese translation of this document is available at [ARCHITECTURE.zh-CN.md](ARCHITECTURE.zh-CN.md).