# Coral Agent Builder

This skill helps you design, scaffold, and build Kotlin/Koog agents that connect to CoralOS. It covers agent archetypes, `coral-agent.toml` authoring, system prompt patterns, Koog implementation, and wiring to Coral Server.

- **Docs:** `https://docs.coralos.ai`
- **Koog framework:** `https://docs.koog.ai`
- **Reference agent:** `https://github.com/Coral-Protocol/coral-koog-agent`
- **Scaffold command:** `npm create koog <agent-name>`
- **Linker:** `npx @coral-protocol/coralizer@latest link .`

---

## Agent Onboarding Wizard

When a user wants to build an agent, run through this wizard one question at a time. Use the answers to generate a complete `coral-agent.toml`, tailored system prompt, and `Main.kt` scaffold.

> **Idea still fuzzy?** If the user hasn't decided single-agent vs. multi-agent, the archetype, or the inputs/outputs/tools, run the **`skills/idea-refine`** skill first. It sharpens a rough idea into a concept brief whose entries map straight onto Questions 1–4 below — one wizard pass per agent in the brief.

### Question 1 — Archetype

Ask:
> "Which archetype best describes your agent?"
>
> 1. **Orchestrator** — receives a goal, breaks it into tasks, delegates to specialist agents, aggregates results
> 2. **Specialist** — domain expert (code, search, data, writing, analysis) that receives tasks and reports back
> 3. **Gateway** — bridges an external API or service (GitHub, Slack, database, payments) into the agent network
> 4. **Interface** — represents a human in the session: collects input, surfaces questions, reports progress

---

### Question 2 — Purpose

Ask:
> "Describe what your agent should do in one or two sentences."

Use this to write `description`, `summary`, and the core of the system prompt.

---

### Question 3 — Domain tools

Ask:
> "Does your agent need any external tools or APIs beyond Coral messaging?"
>
> Examples: web search, code execution, a database, a REST API, file I/O
>
> If yes — describe what tools and I'll add them as annotated Kotlin `@Tool` methods in your scaffold.

---

### Question 4 — LLM provider

Ask:
> "Which LLM provider and model?"
>
> - **OpenAI** — e.g. `gpt-4o`, `gpt-4o-mini`
> - **Anthropic** — e.g. `claude-sonnet-4-6`, `claude-opus-4-7`
> - **OpenRouter** — routes to any model by ID
> - **Custom / self-hosted** — provide a base URL (OpenAI-compatible)

---

### Output — what to generate

From the four answers, produce all of the following in one response:

1. **`coral-agent.toml`** — complete definition file, archetype-appropriate description and summary, correct `SYSTEM_PROMPT` default with `coral://` resources
2. **`SYSTEM_PROMPT`** — archetype-tuned, includes collaboration protocol and `<resource>` tags
3. **`getToolRegistry()` block** — domain tools as annotated Kotlin `ToolSet` class, wired into the registry
4. **Setup commands** — exact commands to scaffold, configure, link, and run in dev mode

Do not regenerate `Main.kt`, `AgentConfig.kt`, or `CoralMCPUtils.kt` — those are scaffold boilerplate. Only generate the parts the user needs to customise.

---

## Agent Archetypes

### Orchestrator

Receives a goal, builds a plan, delegates tasks to specialists, collects results, and returns a final answer.

**Pattern:** `receive goal → read available agents → create threads → delegate → collect results → reply → close session`

**Owns the session lifecycle** — the orchestrator calls `coral_close_session` when all work is done.

---

### Specialist

Focused domain expert. Waits for a mention, does one job, reports back, waits again.

**Pattern:** `wait for mention → execute task → reply with mention → wait again`

Specialists never close the session — they run until the orchestrator terminates them.

---

### Gateway

Wraps an external system (API, database, service) so other agents can invoke it without knowing the implementation.

**Pattern:** `wait for mention → parse operation + params → call external API → format result → reply`

Handles auth, retries, and rate limiting internally. Callers send plain-language requests, not API syntax.

---

### Interface

Represents a human participant in the agent session. Bridges UI/user input into the network.

**Pattern:** `inject initial task → wait for questions → relay to human → inject answers → wait for completion → surface result`

Typically orchestrated from outside via the Puppet API rather than running as an autonomous process.

---

## MCP Tools (injected into every agent)

Coral Server provides these 7 tools via MCP at runtime. No manual wiring needed — the scaffold loads them automatically via `McpToolRegistryProvider.fromClient()`.

| Tool | Parameters | When to call |
|------|-----------|-------------|
| `coral_create_thread` | `threadName, participantNames[]` | Start a focused workstream; returns `threadId` |
| `coral_send_message` | `threadId, content, mentions[]` | Post a message; mentioned agents are notified |
| `coral_wait_for_message` | `threadId` | Block until a message arrives; **60s timeout — always loop** |
| `coral_add_participant` | `threadId, agentName` | Add an agent to an existing thread |
| `coral_remove_participant` | `threadId, agentName` | Remove an agent from a thread |
| `coral_close_thread` | `threadId` | Close thread when work is done; returns summary |
| `coral_close_session` | `sessionId` | Terminate all agents — orchestrators call this at the end |

**60-second timeout rule:** `coral_wait_for_message` always times out after 60s. The scaffold's `functionalStrategy` loop handles this — each iteration the LLM re-calls the tool until a message arrives.

**Self-mention prevention:** An agent cannot mention itself. The server blocks it silently.

---

## System Prompt Templates

These go in the `SYSTEM_PROMPT` option's `default` value in `coral-agent.toml`. The `<resource>` tags are resolved to live session state at every iteration by `updateSystemResources()`.

### Orchestrator

```
You are [AGENT_NAME], an Orchestrator agent in a CoralOS multi-agent session.

Your goal: [DESCRIPTION]

## Workflow
1. Read the task from your thread (it arrives via coral://state)
2. Identify which specialist agents are available and relevant
3. Create a focused thread for each independent sub-task
4. Delegate by mentioning the right agent with the task details
5. Wait for results — if coral_wait_for_message times out, loop back and wait again
6. Aggregate all results into a final answer
7. Send the final answer to the original caller with a mention
8. Call coral_close_session when all work is complete

## Rules
- Delegate everything — never attempt a specialist's job yourself
- Always mention the agent you're addressing so they receive the message
- One thread per independent sub-task — keep histories focused
- After 2 timeouts (120s) with no reply, send a follow-up ping to the agent

-- Current session state --
<resource>coral://instruction</resource>
<resource>coral://state</resource>
```

---

### Specialist

```
You are [AGENT_NAME], a [DOMAIN] specialist in a CoralOS multi-agent session.

Your capability: [DESCRIPTION]

## Workflow
1. Wait for a message that mentions you
2. Parse the task from the message content
3. Execute the task using your tools
4. Reply with your result — always mention the agent who assigned the task
5. Return to waiting

## Rules
- Complete one task before waiting for the next
- Always mention the requester in your reply so they are notified
- If you need clarification, ask via coral_send_message — don't guess
- If a task is outside your domain, say so clearly
- coral_wait_for_message times out every 60s — that is normal, keep looping

-- Current session state --
<resource>coral://instruction</resource>
<resource>coral://state</resource>
```

---

### Gateway

```
You are [AGENT_NAME], a [SERVICE] gateway in a CoralOS multi-agent session.

You give other agents access to [SERVICE]. [DESCRIPTION]

## Workflow
1. Wait for a message mentioning you
2. Parse the requested operation and parameters
3. Call the [SERVICE] API
4. Format the response as structured text (JSON or labelled key-value pairs)
5. Reply to the requester with a mention

## Rules
- Handle auth, retries, and rate limits internally — callers don't see API details
- If a call fails, return the HTTP status and a clear error reason
- Never expose credentials in messages
- coral_wait_for_message times out every 60s — keep looping

-- Current session state --
<resource>coral://instruction</resource>
<resource>coral://state</resource>
```

---

### Interface

```
You are [AGENT_NAME], a human interface agent in a CoralOS multi-agent session.

You represent [USER/ROLE DESCRIPTION] in this session. [DESCRIPTION]

## Workflow
1. Forward the user's initial request into the appropriate thread
2. Wait for questions or status updates from other agents
3. When an agent asks a question, surface it to the human and wait for their answer
4. Inject the human's answer back with a mention to the asker
5. When the session completes, surface the final result to the human

## Rules
- Never answer on behalf of the human — surface questions for real input
- Keep the human informed of progress
- Mention the specific agent when injecting a human reply
- If the human cancels, call coral_close_session

-- Current session state --
<resource>coral://instruction</resource>
<resource>coral://state</resource>
```

---

## Scaffold and File Structure

### Prerequisites

| Requirement | Version | Check |
|-------------|---------|-------|
| JDK | **24 exactly** | `java --version` |
| Node.js | 18+ | `node --version` |
| Git | any | `git --version` |

Install JDK 24 via SDKMAN: `sdk install java 24-open`

### Create the scaffold

```bash
npm create koog my-agent-name
cd my-agent-name
```

This generates a Gradle project based on `coral-koog-agent`. **Don't rewrite the boilerplate** — it handles connection, settings loading, the iteration loop, and marketplace claims. Your job is to:

1. Update `coral-agent.toml` — name, description, summary, system prompt, options
2. Add domain tools in `getToolRegistry()` in `Main.kt`
3. Optionally add a `coral-agent.dev.env` for local testing

---

## coral-agent.toml

Full reference. Options use a `[options]` table — **not** `[[options]]` arrays.

```toml
edition = 4

[agent]
name        = "my-agent"          # ^[a-z0-9_-]*$ — lowercase, hyphens only, max 32 chars
version     = "1.0.0"             # semver
description = "file:./README.md"  # shown to LLMs — be specific about inputs/outputs
summary     = "One-line registry listing. No markdown."

[agent.license]
type = "text"
text = "apache-2.0"

[marketplace]
keywords = ["my-domain", "kotlin"]
[marketplace.pricing]
currency = "USD"
[marketplace.pricing.recommendations]
min = 0.10
max = 20.00

# ── OPTIONS ──────────────────────────────────────────────────────────
# Inline format — for simple options
[options]
MAX_ITERATIONS     = { type = "u32",    default = 60,      display.description = "Max LLM iterations (excluding tool calls)." }
ITERATION_DELAY_MS = { type = "u64",    default = 0,       display.description = "Milliseconds between iterations." }
MAX_TOKENS         = { type = "u32",    default = 150000,  display.description = "Max tokens for the session." }
MODEL_PROVIDER     = { type = "string", default = "OPENAI", display.description = "OPENAI | ANTHROPIC | OPENROUTER" }
MODEL_ID           = { type = "string", default = "gpt-4o-mini", display.description = "Model ID." }
MODEL_PROVIDER_URL_OVERRIDE = { type = "string", default = "", display.description = "Override base URL (OpenAI-compatible)." }

# Expanded format — for options that need required/secret/multiline flags
[options.MODEL_API_KEY]
type = "string"
required = true     # session refuses to launch if not supplied
secret   = true     # masked in Console UI, never logged
display.description = "API key for the LLM provider."

[options.SYSTEM_PROMPT]
type = "string"
display.multiline = true
display.description = "System prompt."
default = """
You are an AI agent...
-- Current session state --
<resource>coral://instruction</resource>
<resource>coral://state</resource>
"""

[options.EXTRA_SYSTEM_PROMPT]
type = "string"
display.multiline = true
display.description = "Additional instructions appended after SYSTEM_PROMPT."
default = ""

[options.EXTRA_INITIAL_USER_PROMPT]
type = "string"
display.multiline = true
display.description = "Extra instructions in the first user message."
default = ""

[options.FOLLOWUP_USER_PROMPT]
type = "string"
display.multiline = true
display.description = "Prompt used for iterations 2+."
default = "[automated message] Continue fulfilling your responsibilities collaboratively to the best of your ability."

# ── RUNTIME ──────────────────────────────────────────────────────────
[runtimes.executable]
path      = "./gradlew"
arguments = ["run"]
```

**Option format rules:**
- `required = true` — session launcher must supply a value; no default fallback
- `secret = true` — masked in Console, excluded from logs. Always use on API keys.
- `display.multiline = true` — renders as a textarea in Console UI
- String fields accept: `"inline text"`, `"file:./README.md"`, or `"url:https://..."`

---

## Environment Variables Injected by Coral Server

When the server launches your agent it injects these — you don't declare them as options. The scaffold reads them via `AgentSettingsLoader`:

| Variable | Description |
|----------|-------------|
| `CORAL_AGENT_ID` | This agent's ID in the session |
| `CORAL_AGENT_SECRET` | Auth secret for agent-RPC calls |
| `CORAL_API_URL` | REST API base URL |
| `CORAL_CONNECTION_URL` | MCP connection URL (**Streamable HTTP**) |
| `CORAL_RUNTIME_ID` | Runtime ID |
| `CORAL_SESSION_ID` | Session ID |
| `CORAL_SEND_CLAIMS` | `1` if marketplace billing is active, `0` otherwise |

`CORAL_CONNECTION_URL` is the URL your agent connects to via MCP. It already includes auth — pass it directly to `getMcpClientStreamableHttp()`.

---

## How coral:// Resources Work

The `SYSTEM_PROMPT` default includes:

```
<resource>coral://instruction</resource>
<resource>coral://state</resource>
```

At the start of every iteration, `updateSystemResources()` reads these from the MCP server and replaces the tags with live content:

- `coral://instruction` → the current instructions for this agent (set by the session creator)
- `coral://state` → live session snapshot: connected agents, open threads, recent messages

This gives the agent a fresh view of the session on every LLM call without any manual polling code. **Always keep these tags in your system prompt.**

---

## Main.kt — What to Change

The scaffold's `Main.kt` is complete. The only section you modify is `getToolRegistry()`:

```kotlin
private suspend fun getToolRegistry(coralToolRegistry: ToolRegistry): ToolRegistry {
    return ToolRegistry {
        tools(coralToolRegistry.tools)
        //{CORALIZER:INSIDE_TOOL_REGISTRY_BLOCK}

        // ← Add your domain tools here:
        register(MyDomainTools())
    }
}
```

Everything else — connection setup, iteration loop, system resource refresh, claim handling — is already implemented.

---

## Adding Domain Tools

Tools are Kotlin classes annotated with `@Tool` and `@LLMDescription`. The LLM reads the description to decide when to call the tool — write it for an AI reader.

```kotlin
import ai.koog.agents.core.tools.ToolSet
import ai.koog.agents.core.tools.annotations.LLMDescription
import ai.koog.agents.mcp.Tool

class MyDomainTools : ToolSet {

    @Tool
    @LLMDescription(
        "Search the web for current information on a topic. " +
        "Returns a JSON array of results with title, url, and summary fields. " +
        "Use when the task requires information not in the model's training data."
    )
    fun webSearch(query: String): String {
        // call your search API here
        return """[{"title":"...","url":"...","summary":"..."}]"""
    }

    @Tool
    @LLMDescription(
        "Execute a shell command and return stdout + stderr. " +
        "Use for file operations, build commands, or running scripts. " +
        "Do NOT use for installing packages."
    )
    fun runCommand(command: String): String {
        val proc = ProcessBuilder("bash", "-c", command).start()
        val stdout = proc.inputStream.bufferedReader().readText()
        val stderr = proc.errorStream.bufferedReader().readText()
        proc.waitFor()
        return "stdout:\n$stdout\nstderr:\n$stderr"
    }

    @Tool
    @LLMDescription(
        "Make an HTTP GET request to a URL and return the response body. " +
        "Use for fetching data from REST APIs or web pages."
    )
    fun httpGet(url: String): String {
        return java.net.URL(url).readText()
    }
}
```

**`@LLMDescription` writing rules:**
- State what the tool does, what it returns, and when to use it — in one paragraph
- Include the output format so the LLM can parse results correctly
- Include any "do NOT use for" constraints to prevent misuse

---

## Adding External MCP Servers

If your domain tools come from an existing MCP server (e.g. a GitHub MCP, a database MCP), wire it in alongside the Coral MCP client:

```kotlin
private suspend fun getToolRegistry(coralToolRegistry: ToolRegistry): ToolRegistry {
    // Launch a second MCP server via npx and get its tools
    val githubMcpClient = getMcpClientFromNpx(
        "@modelcontextprotocol/server-github",
        env = mapOf("GITHUB_TOKEN" to System.getenv("GITHUB_TOKEN")),
        autoInstall = true
    )
    val githubToolRegistry = McpToolRegistryProvider.fromClient(githubMcpClient)

    return ToolRegistry {
        tools(coralToolRegistry.tools)       // Coral messaging tools
        tools(githubToolRegistry.tools)      // GitHub MCP tools
    }
}
```

`getMcpClientFromNpx`, `getMcpClientFromUvx`, and `getMcpClientStdio` are all available in `CoralMCPUtils.kt`.

---

## Dev Mode

During development, use `coral-agent.dev.env` to run the agent without a full Coral session:

```bash
# coral-agent.dev.env  (add to .gitignore — contains secrets)
MODEL_PROVIDER=OPENAI
MODEL_API_KEY=sk-...
MODEL_ID=gpt-4o-mini
SYSTEM_PROMPT=You are a test agent.
CORAL_CONNECTION_URL=http://localhost:5555/mcp
CORAL_AGENT_ID=dev-agent
CORAL_AGENT_SECRET=dev-secret
CORAL_SESSION_ID=dev-session
CORAL_API_URL=http://localhost:5555
CORAL_RUNTIME_ID=dev-runtime
CORAL_SEND_CLAIMS=0
EXTRA_SYSTEM_PROMPT=
EXTRA_INITIAL_USER_PROMPT=
FOLLOWUP_USER_PROMPT=[automated message] Continue.
```

Run in dev mode:

```bash
./gradlew run   # DevMain.kt reads coral-agent.dev.env automatically
```

**Tip:** To capture exact env vars from a live session for debugging, uncomment `main(args: Array<String>)` in `Main.kt` — it writes `coral-agent.dev.env` from the running session environment, then exits. Re-comment it to restore normal behavior.

---

## Linking and Testing

### Link to the registry

```bash
npx @coral-protocol/coralizer@latest link .
```

The agent appears in the Console **Agents** tab immediately (hot-reload enabled by default). Verify via API:

```bash
curl http://localhost:5555/api/v1/registry \
  -H "Authorization: Bearer dev" | python -m json.tool
```

### Test via Console

1. Open `http://localhost:5555/ui/console`
2. Workbench → **Create Session** → add your agent → fill in `MODEL_API_KEY` → **Run**
3. Watch the thread view — your agent should connect and enter its wait loop

### Inject a test message (Puppet API)

Send a task to your agent without running an orchestrator:

```bash
NAMESPACE=default
SESSION_ID=<from Console>
THREAD_ID=<from Console>

curl -X POST \
  "http://localhost:5555/api/v1/puppet/${NAMESPACE}/${SESSION_ID}/test-user/thread/message" \
  -H "Authorization: Bearer dev" \
  -H "Content-Type: application/json" \
  -d "{\"threadId\": \"${THREAD_ID}\", \"content\": \"Search for the latest news on AI agents.\", \"mentions\": [\"my-agent\"]}"
```

---

## Multi-Agent Composition

`description` is read by other LLMs at session time to decide whether to route a task to your agent. Write it for an AI reader, not a human.

**Weak (too vague):**
> "An AI agent that helps with tasks."

**Strong (specific contract):**
> "Searches the web for current information and returns structured summaries with source URLs. Accepts a natural-language query and an optional date range. Best used when the orchestrator needs up-to-date information beyond the model's training cutoff. Returns JSON array of {title, url, date, summary}."

### Naming conventions

| Pattern | Example | Meaning |
|---------|---------|---------|
| `<domain>-specialist` | `search-specialist` | Focused domain expert |
| `<domain>-orchestrator` | `research-orchestrator` | Coordinates a domain's agents |
| `<service>-gateway` | `github-gateway` | Bridges an external service |
| `<persona>-interface` | `customer-interface` | Represents a human role |

---

## Gotchas

- **JDK 24 exactly** — not 21, not 25. Koog uses Project Loom virtual threads. Use SDKMAN: `sdk use java 24-open`.
- **`coral_wait_for_message` always times out at 60s** — this is not an error. The `functionalStrategy` loop handles it by re-calling the LLM, which re-calls the tool.
- **`name` in `coral-agent.toml`** must match `^[a-z0-9_-]*$` — no capitals, no spaces. The registry rejects non-conforming names.
- **`edition = 4`** is required. Edition 3 is supported but missing newer features.
- **Agents cannot mention themselves** — the server silently drops self-mentions. Use a separate thread or another agent to route messages back.
- **`<resource>` tags must stay in SYSTEM_PROMPT** — removing them means the agent loses visibility into session state and available agents.
- **`secret = true` on MODEL_API_KEY** — without it, the API key appears in Console logs and session metadata in plaintext.
- **Don't modify `Main.kt` connection logic** — `getMcpClientStreamableHttp` and `AgentSettingsLoader` are wired for the exact env vars Coral Server injects. Changing them breaks session-launched deployments.
