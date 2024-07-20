<h1 style="color: #ccc">Deep Agents</h1>

# Agent Harness

>   A mind without a body is only a dream. It is the scaffolding around intelligence &mdash; the harness &mdash; that turns thought into motion, and motion into consequence.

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
    <span class="value">2026-04-14</span>
</div>

## Agent Harness

**Agent Harness** is a term that gained traction around 2025-2026, used by teams at LangChain, Anthropic, and Microsoft as they moved from building prototype agents to running them reliably in production. There is no single fixed definition, but the core idea is consistent across all of them: an agent harness is the infrastructure layer that surrounds a model and makes it work as an agent.

A useful way to think about it is the equation **Agent = Model + Harness**. The model alone is not an agent. It only becomes one when it has surrounding system that lets it plan, act, and operate reliably.

The model is the brain. It reads context, reasons about what to do next, and produces outputs. The harness is everything else. It executes tool calls, manages memory, tracks the state of a task across steps, handles errors, enforces permissions, and applies guardrails. Without the harness, the model can think but cannot act. Without the model, the harness has nothing to run. The two are inseparable.

It helps to separate the harness from the framework. An agent framework gives developers the building blocks to create agents. The harness is the runtime layer that makes those agents actually work in production. The framework is for building. The harness is for running. What makes up a well-designed harness, and why each part matters, is covered below.

## What Makes a Harness

| Component | Description |
|---|---|
| **Plan** | The harness provides the agent with a structured way to break down goals into steps, decide what to do next, and revise its approach based on intermediate results. This is often called the reasoning loop or agent loop. |
| **Memory** | The harness manages what the agent remembers, across a single run (in-context/working memory) and potentially across runs (external/long-term memory). Without managed memory, the agent loses context and repeats itself. |
| **Use Tools** | The harness registers available tools, routes tool calls from the model to actual function execution, and feeds results back into the model's context. The model decides when, but the harness does the execution. |
| **Context / State Management** | The harness tracks the evolving state of a task, including conversation history, intermediate outputs, and current goals. It decides what to keep, compress, or discard as the context window fills. |
| **Error Handling** | The harness catches tool failures, model errors, and unexpected outputs. It can retry, fall back, or surface the error gracefully rather than crashing or silently continuing with bad state. |
| **Long-running Tasks Control** | The harness manages execution that spans many steps, long durations, or asynchronous events. It handles checkpointing, resumption, and coordination when work cannot be done in a single call. |
| **Guardrails** | `Behavioural Constraints` The harness enforces behavioral constraints, such as blocking harmful outputs, limiting scope creep, preventing the agent from taking unintended actions, or applying content policies. |
| **Permission** | `Access Control` The harness enforces which tools, data sources, or actions an agent is allowed to access, based on user identity, role, or policy. Not every agent should be able to do everything. |
| **Approval Flow** | `Access Control` For high-stakes or irreversible actions, the harness pauses execution and routes a decision to a human. This is sometimes called human-in-the-loop. The harness defines when autonomous execution stops and when human confirmation is required. |
| **Operating Environment** | `Blast-Radius Limits` The harness connects the agent to the infrastructure it needs to run: compute, APIs, file systems, databases, credentials, and other external systems. |
| **Safety and Operational Boundaries** | `Blast-Radius Limits` The harness defines the outer limits of what the agent can do, limiting blast radius if something goes wrong. This includes rate limits, cost caps, scope restrictions, and audit logging. |
