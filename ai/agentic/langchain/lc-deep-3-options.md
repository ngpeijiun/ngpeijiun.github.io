<h1 style="color: #ccc">Deep Agents</h1>

# Title

<div class="badge">
    <span class="key">Type</span>
    <span class="value">Journal</span>
</div>
<div class="badge">
    <span class="key">Author</span>
    <span class="value">Ng Pei Jiun</span>
</div>
<div class="badge">
    <span class="key">Note Updated</span>
    <span class="value">2026-04-30</span>
</div>

## Options

`deepagents` has the following core configuration options:

-   Model
-   Tools
-   System Prompt
-   Middleware
-   Subagents
-   Backends (virtual filesystems)
-   Human-in-the-loop
-   Skills
-   Memory
-   Profiles
-   Structured Output

An agent harness is a combination of several different capabilities that make building long-running agent easier:

-   Planning Capabilities
-   Backends (Virtual Filesystem)
-   Permission (Filesystem Permission)
-   Task Delegation (Subagents)
-   Context Engineering (Context and Token Management)
-   Sandboxes (Code Execution)
-   Human-in-the-loop
-   Streaming
-   Harness Profile

Ordered from most fundamental > most operational > most safety-oriented > most customisation-oriented:

Group 1 - Core Intelligence

*What makes it an agent at all.*

1.  Model - the underlying LLM (options)
2.  System Prompt - defines identity, scope, and persona (options)
3.  Planning / Agent Loop - structured reasoning, goal decomposition, step revision (harness, capabilities, intro)

Group 2 - Memory

*What the agent knows and retains.*

1.  Working Memory - in-context state within a single run (harness)
2.  Long-term Memory - external storage persisting across runs (harness, options, intro)

Group 3 - Context & State Management

*How the agent manages its limited cognitive workspace.*

1.  State Tracking - evolving conversation history, intermediate outputs, current goals (harness)
2.  Context Engineering - deciding what to keep, compress, or discard as context fills (harness, capabilities, intro)
3.  Token Management - tracking token usage, enforcing budgets, triggering compression or truncation (harness, capabilities, intro)
4.  Compression - automatic reduction of long conversations (lossless or lossy) (harness, capabilities, intro)

Group 4 - Tool Use & Execution Environment

*How the agent acts on the world.*

1.  Tools - registration, routing, execution, result injection (harness, options)
2.  Backends / Virtual Filesystem - sandboxed file I/O for reading/writing during runs (options, capabilities, intro)
3.  Operating Environment - the landscape of connected systems: APIs, databases, services, credentials (harness)
4.  Sandboxes / Code Execution - isolated environments for running generated code (capabilities)
5.  Structured Output - enforcing typed, parseable responses from the model (options)

Group 5 - Multi-agent & Orchestration

*Scaling beyond a single agent or single call.*

1.  Subagents / Task Delegation - spawning child agents to handle subtasks (options, capabilities, intro)
2.  Long-running Tasks Control - checkpointing, resumption, asynchronous execution (harness)
3.  Streaming - incremental output delivery during long runs (capabilities)

Group 6 - Safety & Human Control

*Keeping the agent within intended boundaries.*

1.  Guardrails - behavioural constraints, blocking unintended actions or outputs (harness)
2.  Permission / Access Control - which tools, filesystems, or APIs the agent may use (harness, capabilities)
3.  Human-in-the-loop / Approval Flow - pausing for human confirmation on high-stakes actions (harness, options)
4.  Safety and Operational Boundaries - blast-radius limit, cost caps, rate limits, audit logging (harness)

Group 7 - Configuration & Extensibility

*Customising, extending, and hardening the system.*

1.  Middleware - intercept and transform inputs/outputs in the agent pipeline (options)
2.  Skills - reusable packaged capability modules attached to agents (options)
3.  Profiles / Harness Profile - preset configurations for different deployment contexts (options, capabilities)
4.  Error Handling - retry logic, fallbacks, graceful failure surfaces (harness)
