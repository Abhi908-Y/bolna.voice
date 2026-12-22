# Voice agent: MRS #4 AI Assessment Day

_One line: who it calls, what it does, and what "done" means._

- Agent ID:
- Call link:
- Languages:

## Components map

```mermaid
flowchart LR
  C[Caller] <--> P[Telephony or web call]
  P --> S[Speech to text] --> L[LLM with prompt] --> T[Text to speech] --> P
  L -->|custom functions| A[Mesa Sandbox API]
  L -->|confirmation| M[Telegram]
  L -->|Transfer Call| H[Human]
```

## Tools

| Tool | Method and path | Filler line | Failure line |
|---|---|---|---|

## Prompt

## Tool JSON

## Setup

1. Create a Bolna agent and paste the welcome message and prompt.
2. Tools tab: add each tool JSON. Put the sandbox key in Bolna only.
3. Add Transfer Call with the human's number.

## Test log

## Metrics

Latency per turn and cost per call are in [one-pager.md](one-pager.md).

## Limits
