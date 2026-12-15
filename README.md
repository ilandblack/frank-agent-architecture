# Frank: how a production Telegram AI agent is built

Frank is an AI agent for expats in Telegram. He answers questions about life in Northern Cyprus, the Republic of Cyprus, Turkey and Spain: documents, residence permits, renting, banks and doctors. Every answer comes with its source and a date. Once an hour he reads local chats, finds the listings in them and puts people who offer something in touch with people who are looking for it. When he doesn't know an answer, he finds it out himself and sends a follow-up to the same chat.

Frank is live in production: [@FrankExpatBot](https://t.me/FrankExpatBot), [frank.mysane.org](https://frank.mysane.org/).

This repository describes how he works inside: the memory, the judge model, research, corrections from people, the nightly review, matchmaking, giveaways and the guardian agent that watches over him. It has no code, prompts or data; it is a case study of the decisions behind an agent that runs on its own in front of real people.

## The main idea

The language model in Frank decides only two things: what to remember and how to answer. Storage, search, context assembly, deadlines and queues are handled by ordinary code. Every model call is saved to a log, so any odd answer can be traced step by step. That is why the agent is predictable and cheap to run.

```mermaid
flowchart TB
    Q[A person asks] --> V[Vector search finds<br/>the nearest memories]
    V --> J{Judge model:<br/>does one fit?}
    J -- fits --> A[Answer with source and date,<br/>linked memories come along]
    J -- nothing fits --> P[Frank says what he knows now<br/>and starts research]
    P --> R[Research agent with web search<br/>saves a new memory]
    R --> F[Follow-up in the same chat]
```

## Numbers

In December 2026 Frank's memory held 386 verified answers, he had read and described 1,069 sources, and he kept 17,519 live listings from local chats.

## How each part works

| Part | In short |
|---|---|
| [Memory](docs/memory.md) | Ready answers with sources and a freshness date instead of an archive of texts; links grow from use |
| [Judge](docs/judge.md) | Vector search finds candidates, a separate model decides which of them fit |
| [Research](docs/research.md) | When there is no answer, a research agent looks for official sources and Frank writes back |
| [Corrections](docs/corrections.md) | People can correct Frank; how much he trusts a correction depends on who sent it |
| [Sleep](docs/sleep.md) | At night memory is merged, rechecked and refreshed |
| [New region](docs/new-region.md) | Before the first question, Frank reads the region's chats and portals and researches common questions |
| [Matchmaking](docs/matchmaking.md) | Requests and offers from chats are matched, and both sides get a message |
| [Promotion](docs/promotion.md) | Frank builds a semantic core from what people ask and writes his own posts and articles |
| [Giveaways](docs/giveaways.md) | Partner giveaways with an invitation tree and a winner picked by public drand randomness |
| [Guardian agent](docs/guardian.md) | A separate agent watches Frank around the clock and fixes failures on its own |
| [Decisions](docs/decisions.md) | The design decisions behind all of the above, and why |

## Under the hood

| Area | What is used |
|---|---|
| Code and data | TypeScript, PostgreSQL with pgvector |
| Conversation | GPT-6 Luna, OpenAI Responses API |
| Research | GPT-6.1 Terra with web search |
| Judge, chat parsing | OpenAI Decisions API |
| Vectors, voice | text-embedding-3-small, gpt-4o-mini-transcribe |
| Telegram | grammY, MTProto |
| Observability | A trace of every model call, alerts, spend caps |
| Runtime | Node.js, Docker |

## Licence

The texts and diagrams in this repository are under [CC BY 4.0](LICENSE): you can reuse them with a link back.

## Who made this

I'm Iland Black, an AI-Native Product Engineer with about 25 years in software. I build AI agents, Telegram bots and LLM integrations for businesses. More case studies are at [ai.mysane.org](https://ai.mysane.org/en/), my résumé is at [iland.mysane.org](https://iland.mysane.org/en/), and you can reach me on Telegram at [@SynthesizeMe](https://t.me/SynthesizeMe).
