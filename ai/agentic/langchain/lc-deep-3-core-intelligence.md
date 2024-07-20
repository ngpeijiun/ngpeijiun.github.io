<h1 style="color: #ccc">Deep Agents</h1>

# Core Intelligence

>   [quote]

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
    <span class="value">2026-05-08</span>
</div>

## Overview

*What makes it an agent at all.*

1.  Model - the underlying LLM (options)
2.  System Prompt - defines identity, scope, and persona (options)
3.  Planning / Agent Loop - structured reasoning, goal decomposition, step revision (harness, capabilities, intro)

## Model

1.  Deep Agents work with any [LangChain chat model](https://docs.langchain.com/oss/python/langchain/models) that supports [tool calling](ttps://docs.langchain.com/oss/python/langchain/models#tool-calling). Pass a model string in `provider:model` format, such as `google_genai:gemini-3.1-pro-preview`, `openai:gpt-5.4`, or `anthropic:claude-sonnet-4-6`. Under the hood, the string is resolved via `init_chat_model`. When you need to control specific model parameters, initialise the model yourself and pass the instance instead. See [supported models](https://docs.langchain.com/oss/python/deepagents/models#supported-models) for all providers and [suggested models](https://docs.langchain.com/oss/python/deepagents/models#suggested-models) for tested recommendations.

    ```python
    from langchain.chat_models import init_chat_model
    from deepagents import create_deep_agent

    # pass a model string — uses default parameters
    agent = create_deep_agent(model="openai:gpt-5.4")

    # or initialise the model directly to control specific parameters
    model = init_chat_model(
        model="openai:gpt-5.4",
        max_tokens=4096,
    )
    agent = create_deep_agent(model=model)
    ```

2.  LangChain chat models automatically retry failed API requests with exponential backoff. For long-running tasks on unreliable networks, consider raising `max_retries` to 10–15 and pairing it with a checkpointer so progress is preserved across failures. Raise `timeout` to 120 seconds for slow connections.

    ```python
    agent = create_deep_agent(
        model="google_genai:gemini-3.1-pro-preview",
        max_retries=10,
        timeout=120,
    )
    ```

3.  If your application lets users choose a model at runtime (for example via a UI dropdown), use [middleware](https://docs.langchain.com/oss/python/langchain/middleware) to swap the model without rebuilding the agent. Pass the user's selection through [runtime context](https://docs.langchain.com/oss/python/langchain/agents#dynamic-model), then use a `wrap_model_call` middleware to override the model on each invocation.

    ```python
    from dataclasses import dataclass
    from langchain.chat_models import init_chat_model
    from langchain.agents.middleware import wrap_model_call, ModelRequest, ModelResponse
    from deepagents import create_deep_agent
    from typing import Callable

    @dataclass
    class Context:
        model: str

    @wrap_model_class
    def configurable_model(
        request: ModelRequest,
        handler: Callable[[ModelRequest], ModelResponse],
    ) -> ModelResponse:
        model_name = request.runtime.context.model
        model = init_chat_model(model_name)
        return handler(request.override(model=model))

    agent = create_deep_agent(
        model="google_genai:gemini-3.1-pro-preview",
        middleware=[configurable_model],
        context_schema=Context,
    )

    # invoke with the user's model selection
    result = agent.invoke(
        {"messages": [{"role": "user", "content": "Hello!"}]},
        context=Context(model="openai:gpt-5.4")
    )
    ```

    For more dynamic patterns such as routing by task complexity or cost, see [Dynamic model](https://docs.langchain.com/oss/python/langchain/agents#dynamic-model) in the LangChain agents guide.
