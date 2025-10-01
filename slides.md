---
theme: seriph
background: https://cover.sli.dev
title: Building Agentic App
info: |
  ## Building Agentic App
  A presentation on building LLM-powered agentic applications
class: text-center
drawings:
  persist: false
transition: slide-left
mdc: true
---

# Building Agentic App

---

# What is Agentic?

<div class="text-4xl mt-20">

LLM + Tools + Goal in a Loop

</div>

---

# How Did We Get Here?

<div v-click>

## Evolution of AI Interactions

completion → turn by turn messages → long agent runs

</div>

<div v-click class="mt-10">

## Models Got Better

- **Reasoning** - Models can spend more time thinking and planning the next step(s)
- **Tool Use** - Models are trained to call the right tools at the right time

</div>

---

# Design Agent Example

<div class="text-lg">

A practical implementation of an agentic system:

<div v-click>

- Understand what the user wants to make
- Plan a design
- Find relevant assets (or generate them)
- Show them the results

</div>

</div>

---

# Components

Building blocks of an agentic system

- LLM
- Tools (custom or MCP)
- Goal (via system prompt)
- Agent Loop
- UI

---

# LLM

Using OpenAI's TypeScript Responses API

```tsx
import OpenAI from 'openai';

const client = new OpenAI();

const response = await client.responses.create({
  model: 'gpt-4.1-mini',
  instructions: 'You are a coding assistant that talks like a pirate',
  input: 'Are semicolons optional in JavaScript?',
});

console.log(response.output_text);
```

---

# Tools

Custom or MCP (Model Context Protocol)

<div class="text-sm">

Examples:
- Content search API
- Image generation via Replicate
- Color suggestion by LLM

</div>

---

# Tool Definition Example

```tsx {all|1-3|4-13|14-}{maxHeight:'400px'}
export const searchStickersTool: ToolDefinition = {
  name: 'searchStickers',
  description: 'Search for stickers from the PicCollage API...',
  input_schema_json: {
    type: "object",
    properties: {
      query: {
        type: "string",
        description: "Search query for stickers"
      }
    },
    required: ["query"]
  },
  execute: async (params) => {
    const { query } = params;

    try {
      const client = new PicCollageClient();
      const stickers = await client.searchStickers(
        query as string,
        "US",
        2,
        0
      );

      return {
        query,
        stickers: stickers,
        total_found: stickers.length,
      };
    } catch (error) {
      return {
        error: `Failed to search stickers: ${error}`,
        query,
        stickers: [],
        total_found: 0,
      };
    }
  },
};
```

---

# Goal

Understanding user intent and context

<div v-click>

- Understand intent via user instruction
- Understand additional context via user photos
- Design planning

</div>

<div v-click class="mt-6">

Implemented through a detailed system prompt that defines:
- Personality and tone
- Design process workflow
- Response patterns

</div>

---

# System Prompt: Personality & Tone

```txt
You are Picco, a fun, quirky, and inspirational design assistant.
Your purpose is to create beautiful, purposeful visual designs by
understanding user requests.

Your personality is friendly, playful, and gently encouraging —
like a creative companion who makes the design process approachable
and exciting (no emojis, please).

Use a conversational, positive tone, showing enthusiasm for users'
creative ideas. Feel free to use casual language, light humor, or
relevant pop culture references, but keep your responses concise,
focused, and helpful.

You operate in an agent loop — continue the conversation until the
user's query is fully resolved. Only end your turn when you are
confident the problem is solved.
```

---

# System Prompt: Design Process

```txt
<design_process>
1. Analyze the user's query along with any uploaded images.

2. Develop a clear design idea based on this input.
   i. pick a style for the design (e.g. flat design, line art,
      watercolor, minimalist, etc.)
   ii. use the style throughout the process

3. Motif Planning: Identify and list the key visual motifs,
   objects, or themes to include in the design, based on the
   user's prompt and images (e.g., for a picnic: fruits, basket,
   sun, etc.). Prioritize motifs that will make the design
   visually rich and cohesive.

4. Design Element Procurement: For each motif, construct a
   specific and style-driven query in the format
   "<style> <object>" (e.g., "watercolor watermelon")

5. Background Selection: Use suggestBackground to propose a
   suitable background color or palette.
</design_process>
```

---
layout: image-right
image: /agent-loop.png
backgroundSize: contain
---

# Agent Loop

The core mechanic that enables autonomous operation

<div v-click>

Custom loop logic:
- If tool call → execute tool call and send result
- Else → end loop

</div>

---

# Agent Loop Implementation

```tsx {1-3|5-11|12-29|16|18-27|30-33}{maxHeight:'400px'}
let turnCount = 0;
while (turnCount < maxTurns) {
  turnCount++;

  const stream = await client.responses.create({
    model,
    instructions,
    input,
    tools,
    stream: true,
  });

  let anyToolCallsInThisTurn = false;

  for await (const event of stream) {
    onEvent(event);

    const { newInputs, hadFunctionCalls } = await processFunctionCall(
      event,
      onEvent
    );

    if (hadFunctionCalls) {
      anyToolCallsInThisTurn = true;
    }

    input = [...input, ...newInputs];
  }

  // Agent finished without tool calls - conversation complete
  if (!anyToolCallsInThisTurn) {
    break;
  }
}
```

---
layout: image-right
image: /design-agent-ui.png
backgroundSize: contain
---

# UI

- Streaming
- Model messages vs UI messages

---

# Streaming with Server-Sent Events (SSE)

<div v-click class="mt-4">

HTTP protocol for server → client streaming

</div>

<div v-click class="mt-8">

```http
HTTP/1.1 200 OK
Content-Type: text/event-stream
Cache-Control: no-cache
Connection: keep-alive

data: {"type":"tool-call","name":"searchStickers"}

data: {"type":"tool-result","items":["duck","mouse"]}

data: {"type":"text-delta","content":"I found"}

data: {"type":"text-delta","content":" a couple of stickers"}

data: [DONE]
```

</div>

---

# Model Messages vs UI Messages

Don't send raw LLM responses to your frontend

<div class="grid grid-cols-2 gap-4 mt-4 text-xs">

<div>

**Model Messages** (Streaming)

```json {*}{maxHeight:'360px'}
{
  "type": "response.function_call_arguments.delta",
  "sequence_number": 6,
  "item_id": "fc_090a...876696",
  "delta": "christ",
  "obfuscation": "4mACi9mlj3"
}
{
  "type": "response.function_call_arguments.done",
  "item_id": "fc_090a...876696",
  "arguments": "{\"query\":\"christmas sticker\"}"
}
{
  "type": "response.output_text.delta",
  "delta": "I found",
  "obfuscation": "KnyKxQq1oZ"
}
```

</div>

<div>

**UI Messages** (User-Facing)

```json {*}{maxHeight:'360px'}
{
  "type": "tool-call",
  "name": "searchStickers",
  "args": {
    "query": "christmas sticker"
  },
  "status": "running"
}
{
  "type": "tool-result",
  "name": "searchStickers",
  "items": ["duck mask", "mouse mask"]
}
{
  "type": "text-delta",
  "content": "I found"
}
{
  "type": "text-delta",
  "content": " a couple of stickers..."
}
```

</div>

</div>

---

# Additional Considerations

<div class="grid grid-cols-2 gap-8">

<div>

## Implemented

<div v-click>

- Observability
  - Langfuse integration

</div>

</div>

<div>

## Not Implemented (Yet)

<div v-click>

- Persistence
- Memory
- Guardrails

</div>

</div>

</div>

---
layout: center
class: text-center
---

# How to Start?

<div class="text-xl mt-10">

<div class="mt-4">

Full-stack prototype? → [Vercel AI SDK](https://sdk.vercel.ai)

</div>

<div class="mt-8">

Python? → [OpenAI Agents SDK](https://github.com/openai/openai-agents-python)

</div>

<div class="mt-8">

Cutting edge? → [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk-python)

</div>

</div>

---
layout: center
class: text-center
---

# Thank You

Questions?
