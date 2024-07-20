<h1 style="color: #ccc">Prompt Engineering</h1>

# Introduction

>   Great prompts turn LLM from a text generator into a disciplined thinking partner.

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
    <span class="value">2026-05-01</span>
</div>

## Introduction

LLMs are capable, but direction-dependent. The same model can produce generic, forgettable output — or sharp, well-reasoned analysis. The difference is rarely the model itself. It is the prompt. Prompting is not just typing a question and hoping for the best. It is a skill, and like any skill, it can be learned and improved.

The goal is to move beyond treating LLMs as text generators. A text generator responds to whatever you type. A thinking partner reasons alongside you — it structures problems, explains its logic, checks its own work, and adapts to your needs. That shift does not come from memorising clever phrases. It comes from learning how to guide the model: what to tell it, when to tell it, and how to frame what you want.

This article builds that skill in layers. It starts with the basics of clear, specific input, then shows how to get the model to reason out loud. From there, it covers how to set the right context before the model begins, how to break hard problems into manageable steps, and finally how to work effectively with long documents. Each section builds on the last, so by the end, you will have a complete toolkit for working with LLMs as a genuine thinking partner.

## Be Clear, Be Specific

The model can only work with what you give it. Vague prompts force it to fill gaps with assumptions, and those assumptions are rarely yours. **Basic prompting** is the first prompting skill you can learn — and as the name suggests, it asks nothing more than to be clear and specific: say directly what you want, specify the output format so the model knows what done looks like, and break instructions into sequential steps so nothing gets merged or skipped. It is about removing ambiguity before the model even begins, nothing more.

```markdown
Basic Prompting

1.  Be clear and direct.
2.  Be specific about output format.
3.  Provide instructions as sequential steps.
```

Even well-written instructions, however, leave room for interpretation — especially around tone, structure, and edge cases. This is where **multishot prompting** helps. Instead of describing what you want in words alone, you show the model through examples. A few well-chosen examples enforce consistent output structure, reduce misinterpretation, and implicitly communicate the style and level of detail you expect. Two to five examples is the practical sweet spot. Adding more rarely improves quality and introduces noise.

```markdown
Multishot Prompting

1.  To reduce misinterpretation of instructions.
2.  To enforce uniform output structure and adhere to specific format.
3.  Include 2-5 examples, as adding more examples usually does not improve output quality.
```

Together, these two techniques establish input quality as the foundation. When the model understands your task, your format, and your expectations, you are set up to get useful output. But clarity of input does not guarantee clarity of reasoning. A model can understand your question perfectly and still arrive at the wrong answer by skipping steps or making leaps. That is a different problem — and it calls for a different technique.

## Make It Think Out Loud

Clarity of input is necessary, but it is not enough. A model can understand your question perfectly and still arrive at the wrong answer — by skipping steps, making leaps, or collapsing a multi-step problem into a single guess. The root cause is that without an instruction to reason, the model jumps straight to the output. There is no hidden reasoning happening behind the scenes — if the model does not write out its thinking, no thinking takes place. This is the problem that **chain-of-thought (CoT) prompting** solves.

> **Note:** Dedicated reasoning models — such as OpenAI o3 and DeepSeek-R1 — are an exception. They are trained to reason internally before producing a response, sometimes exposing that process as a visible thinking block. For those models, chain-of-thought is built in. The techniques in this section apply to standard models, where reasoning must be explicitly prompted.

The simplest form requires almost nothing: add a phrase like *"think step-by-step"* to your prompt. That single instruction shifts the model from reaching for an answer to working toward one. It produces intermediate steps, which force logical progression and surface errors that would otherwise be invisible. This is **basic chain-of-thought** — low effort, broadly applicable, and effective for most tasks that require more than recall.

```markdown
Basic Chain-of-Thought

1.  Add "think step-by-step" to your prompt.
2.  The model must output its thinking — no output means no thinking.
3.  Use for any task a human would need to reason through.
```

When the task has a clear reasoning structure, leaving it implicit risks the model inventing one that does not match your intent. **Guided chain-of-thought** solves this by outlining the specific steps you want the model to follow before it produces its answer. You set the reasoning path; the model walks it. This is especially useful when the order of reasoning matters, or when you want the model to consider factors it might otherwise skip.

```markdown
Guided Chain-of-Thought

1.  Outline the specific reasoning steps in your prompt.
2.  Use <thinking-steps> tags to define the structure clearly.
3.  Use when the reasoning path matters, not just the conclusion.
```

For complex or high-stakes tasks, it helps to separate the model's reasoning from its final answer entirely. **Structured chain-of-thought** uses XML tags — typically `<thinking>` and `<answer>` — to keep the two distinct. The thinking block becomes a workspace: the model can explore, reconsider, and self-correct before committing to an answer. It also makes debugging easier — when the output is wrong, you can read the thinking and see exactly where the reasoning went off track.

```markdown
Structured Chain-of-Thought

1.  Use <thinking> and <answer> tags to separate reasoning from the final answer.
2.  The thinking block acts as a workspace for the model to reason before committing.
3.  Use for high-stakes tasks or when you need to audit the model's reasoning.
```

These three variants give you full control over how the model reasons through a task. But reasoning well during a task is different from being well-positioned before it begins. How you frame the model's role, how you structure the prompt itself, and where you set the starting point all shape what follows. That is what the next section covers.

## Set the Stage

Role Prompting + Semantic Prompting + Prefill (all about framing and structure)

## Break It Down

Prompt Chaining &mdash; divide & conquer, parallel execution, self-correction

## Handling Long Documents

Long Context Prompting

---

Old sections below


## Chain-of-Thought (CoT)

1.  Use CoT for tasks that a human would need to think through.

### Debugging

1.  See the model's thought process and pinpoint where the prompts may be unclear.

### Basic Prompt

1.  Always have the model output its thinking. Without outputting its thought process, no thinking occurs!
2.  Include "think step-by-step" in your prompt.
3.  Example:
    ```prompt
    Some instructions here...

    Think step-by-step before you write the email.
    ```

### Guided Prompt

1.  Outlined specific steps for the model to follow in its thinking process.
2.  Example:
    ```prompt
    Think step-by-step before you write the email:

    <thinking-steps>
    1.  ...
    2.  ...
    </thinking-steps>
    ```

### Structured Prompt

1.  Use XML tags like `<thinking>` and `<answer>` to separate reasoning from the final answer.
2.  Example:
    ```prompt
    Think step-by-step before you write the email and output your thought process
    into a <thinking> tag:

    <thinking-steps>
    1.  ...
    2.  ...
    </thinking-steps>
    ```

## Role Prompting

1.  Give LLM a role within a system prompt. Put everything else, like task-specific instructions, into the user prompt instead.
2.  Role prompting enhances an LLM's performance in specialised scenarios, such as legal analysis or financial modelling, adjusts its communication style, and helps it stay within the bounds of the prompting requirements.
3.  Experiment with roles! A "*data scientist*" might see different insights than a "*marketing strategist*" for the same data. A "*data scientist specialising in customer insight analysis for Fortune 500 companies*" might yield different results still!

## Semantic Prompting

1.  Use tags like `<instructions>` and `<examples>` to clearly separate different parts of your prompts.
2.  Use tags like `<thinking>` and `<answer>` to easily extract specific parts of the output.
3.  Use nested tags for hiearchical content.
4.  Example:
    ```prompt
    Classify the emails.

    <instructions>
    ...
    </instructions>
    ```

## Prefill Prompting

1.  Guide LLM's response by prefilling the assistant message. A few prefilled sentences can vastly improve LLM's performance.
2.  Prefilling `{` forces LLM to skip the preamble and directly output the JSON object.

## Prompt Chaining (Prompt Decomposition)

### Background

1.  LLM can sometimes drop the ball if you try to handle everything in a single prompt. Chain-of-Thought (CoT) prompting is great, but what if your task has multiple distinct steps that each requires in-depth thought?

### Divide and Conquer

1.  Chaining &mdash; Breaking down complex tasks into smaller, manageable subtasks.
2.  Accuracy &mdash; Each subtask gets LLM's full attention, reducing errors.
3.  Clarity &mdash; Simpler subtasks mean clearer instructions and outputs.
4.  Traceability &mdash; Easily pinpoint and fix issues.

### When to Use

1.  Use prompt chaining for multi-step tasks like research synthesis, document analysis, or iterative content creation. When a task involves multiple transformations, citations, or instructions, chaining prevents LLM from dropping or mishandling steps. Remember, each step in the chain gets LLM's full attention!

### Debugging

1.  If the LLM misses a step or performs poorly, isolate that step in its own prompt. This lets you fine-tune problematic steps without redoing the entire tasks.

### Parallel Execution

1.  For tasks with independent subtasks (like analysing multiple docs), create separate prompts and run them in parallel for speed.

### Self-Correction Chains

1.  You can chain prompts to have LLMs to review its own work! This catches errors and refines output, especially for high-stakes tasks.

## Long Context Prompting

### Longform Data at the Top

1.  Place your long documents and inputs (~20k+ tokens) near the top of your prompts, above your examples, instructions, and restrictions. This can significantly improve LLM's performance.
2.  Queries at the end can improve response quality by up to 30% in tests, especially with complex, multi-document inputs.

### Semantically Structured Documents

1.  When using multiple documents, wrap each document in `<document>` tags with `<document-content>` and `<source>` (or other metadata) for clarity.

### Ground Responses in Quotes

1.  Ask LLM to quote relevant parts of the documents first before carrying out its tasks.
2.  This helps LLM cut through the "noise" of the rest of the document's contents.
