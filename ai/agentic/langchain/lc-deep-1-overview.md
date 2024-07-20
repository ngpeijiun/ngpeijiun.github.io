<h1 style="color: #ccc">Deep Agents</h1>

# Introduction

>   An agent without memory forgets; without planning, it wanders; without delegation, it cannot grow beyond itself. The harness is what transforms a model into something that can truly work.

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
    <span class="value">2026-04-19</span>
</div>

## Overview

`deepagents` is an [agent harness](/ai/agentic/langchain/lc-deep-2-agent-harness.md) &mdash; a standalone library built on LangChain's core building blocks and the LangGraph runtime. An agent harness is the infrastructure layer that surrounds a model and turns it into a working agent: it runs the execution loop, manages tool calls, tracks state, and enforces control flow so the model can focus entirely on reasoning.

What sets `deepagents` apart is what it bundles into the harness out of the box: task planning, file system tools for context management, subagent spawning for isolating complex work, and long-term memory that persists across conversations. These capabilities are available from the start, without requiring custom wiring, making it practical for both simple tasks and long-running, multi-step workflows.

The `deepagents` repository ships three components: the **Deep Agents SDK** for building agents programmatically, the **Deep Agents CLI**, a terminal coding agent built on the SDK, and an **ACP integration** for connecting `deepagents` to code editors like Zed.

## Create a Deep Agent

```python
# pip install -qU deepagents
from deepagents import create_deep_agent

def get_weather(city: str) -> str:
    """Get weather for a given city."""
    return f"It's always sunny in {city}!"

agent = create_deep_agent(
    tools=[get_weather],
    system_prompt="You are a helpful assistant",
)

# Run the agent
agent.invoke(
    {"messages": [{"role": "user", "content": "what is the weather in sf"}]}
)
```

## When to Use the Deep Agents

The Deep Agents SDK is the right choice when a task is too complex or too long-running for a simple agent loop. These are tasks that require:

-   **Multi-step decomposition** &mdash; a plan to track progress across many steps.
-   **Context management** &mdash; growing context that exceeds a single prompt, handled through file system tools and summarisation.
-   **Subagent delegation** &mdash; delegate work to specialised subagents for context isolation and to handle complex sub-tasks independently.
-   **Long-term memory** &mdash; remembering what happened in previous conversations.

If a task calls for all of these together, the SDK gives you a harness that handles them without requiring custom wiring.

It is also a good fit when you need operational control that goes beyond the task itself. You can swap the filesystem backend to match your deployment &mdash; in-memory for testing, local disk for development, or a durable store for production &mdash; and choose a sandboxed execution environment for running shell commands safely. You can restrict which files an agent is allowed to read or write using declarative permission rules, and require human approval before sensitive operations proceed through human-in-the-loop workflows. The SDK is also model-agnostic, so you can use any model that supports tool calling without being locked into a specific provider.

If the task is straightforward and does not need any of these capabilities, the added structure is unnecessary overhead. LangChain's `create_agent` or a custom LangGraph workflow is a lighter and more appropriate starting point.
