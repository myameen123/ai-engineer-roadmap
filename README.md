# Free AI Engineer Roadmap

**Learn to build SaaS products with LLMs, RAG and agents, using only free resources.**
Ten stages, a mini project for each one, and a capstone app that ties everything together.

| | |
|---|---|
| **Who it's for** | Developers who can already build and deploy a web app. Projects assume TypeScript/Next.js; Python-first courses are flagged. |
| **Time** | About 25 weeks of stages plus an 8-week capstone: roughly 33 weeks, or 300-320 hours, at 9-10 hours a week (estimates) |
| **Cost** | $0: free courses, free model tiers, local models and free hosting tiers with no card |
| **Full details** | [ROADMAP.md](ROADMAP.md) has every link, what to skip, "done when" criteria and the full capstone spec |

Last researched: **December 13, 2026**. Free tiers change often, so check limits before you rely on them.

---

## The one-minute intuition

An AI engineer is a software engineer who builds reliable products on top of LLM APIs. You don't train models. You build the system around the model and prove it works. In the words of applied-llms.org, "the model isn't the product, the system around it is".

This is what that system looks like. Each part maps to a stage of the roadmap.

```mermaid
flowchart LR
  U["User"] --> APP["Your app<br/>auth, tenants, quotas<br/>(Stage 8)"]
  APP --> CTX["Context assembly<br/>prompt + docs + tool results<br/>(Stage 2)"]
  CTX <--> RAG[("Retrieval<br/>vector + keyword search<br/>(Stage 3)")]
  CTX --> GW["Model gateway<br/>routing, caching, fallback<br/>(Stage 7)"]
  GW --> LLM["LLM<br/>(Stage 1)"]
  LLM --> TOOLS["Tools and MCP<br/>the agent loop<br/>(Stage 4)"]
  TOOLS --> CTX
  LLM --> OUT["Typed output<br/>(Stage 2)"]
  OUT --> U
  APP -.-> OBS["Traces: latency, cost, errors<br/>(Stage 6)"]
  OBS -.-> EV["Evals: tests for AI output<br/>(Stage 5)"]
  EV -.-> CTX
```

Stage 9, AI system design, is the skill of drawing this diagram for a new product, with budgets for quality, latency and cost.

### Each idea in one or two sentences

| Idea | Intuition | Stage |
|---|---|---|
| **LLM** | A very well-read autocomplete: it predicts the next token from whatever is in its context window. It knows nothing about your customer unless you put it there. | 1 |
| **Context engineering** | The model sees only what you send it. Your job is to send the smallest set of high-signal tokens that gets the right answer. | 2 |
| **Structured output** | Treat the model like an unreliable API: ask for JSON that matches a schema, then validate it. | 2 |
| **RAG** | An open-book exam: search the customer's documents first, then let the model answer from those pages and cite them. Most RAG failures are search failures, not writing failures. | 3 |
| **Agent** | An LLM in a loop with tools: it picks a tool, sees the result and repeats until the task is done. A first version is a couple of hundred lines with no framework. | 4 |
| **MCP** | One standard way to expose your app's data and actions to any AI client, much like a common port for plugging in devices. | 4 |
| **Evals** | Unit tests for output that varies. Read real outputs, name the failures, turn them into tests, and run them in CI. | 5 |
| **Observability** | A flight recorder for every request: prompt, model, tokens, cost and latency. Without traces you can't find failures. | 6 |
| **Cost and latency** | Latency comes mostly from output tokens. Cost grows with everything you send again on each call. The main levers are shorter answers, caching the fixed start of the prompt, and trying a small model first. | 7 |
| **Deployment** | The web app you already know, plus four AI traps: long agent runs hitting serverless time limits, per-customer token budgets, rate-limited model providers, and free tiers that sleep. | 8 |
| **AI system design** | Placing the model inside a whole system, with an explicit budget for quality, latency and cost at every step. | 9 |

### Three rules behind the order

1. **Evals start in Stage 2, not at the end.** Every mini project ships with a small test file. Stages 5-7 then run as one loop: traces, then error analysis, then evals, then evals gating every cost cut.
2. **Deploy from Stage 2 onward.** You already know how to ship web apps, so Stage 8 covers only the AI-specific problems.
3. **System design runs alongside.** Read 1-2 hours a week from Stage 2, then spend two dedicated weeks on design before the capstone.

---

## The path

```mermaid
flowchart LR
  subgraph F["Foundations"]
    S0["0 Free model access"] --> S1["1 How LLMs work"] --> S2["2 APIs and context"]
  end
  subgraph B["Build"]
    S3["3 RAG"] --> S4["4 Agents and MCP"]
  end
  subgraph M["Measure and ship"]
    S5["5 Evals"] --> S6["6 Observability"] --> S7["7 Cost and latency"] --> S8["8 Deployment"]
  end
  S2 --> S3
  S4 --> S5
  S8 --> S9["9 System design"] --> C["Capstone"]
```

| # | Stage | Weeks | Start with (free) | Mini project | Done when |
|---|---|---|---|---|---|
| 0 | Free model access | 0.5 | Gemini free tier, Groq, OpenRouter free models, Ollama (local) | Provider switchboard | The same request works on 4 providers by changing one setting, with usage logs and daily caps |
| 1 | How LLMs work | 1.5 | [Karpathy: Deep Dive into LLMs](https://www.youtube.com/watch?v=7xTGNNLPyMI), [3Blue1Brown](https://3blue1brown.com/topics/neural-networks) | Sampling and model-comparison lab | Outputs side by side at 3 temperatures, plus a note explaining 3 differences you observed |
| 2 | APIs and context engineering | 3 | [Vercel AI SDK Academy](https://vercel.com/academy/ai-sdk), [Anthropic: context engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) | Paste-anything-to-typed-JSON extractor | `npm run eval` on 20 labelled examples prints schema-valid rate and field accuracy per provider; deployed |
| 3 | RAG | 4 | [Anthropic: Contextual Retrieval](https://www.anthropic.com/engineering/contextual-retrieval), [Jason Liu on RAG](https://jxnl.co/writing/2025/01/24/systematically-improving-rag-applications/), [Supabase pgvector workshop](https://github.com/supabase-community/chatgpt-your-files), [LLM Zoomcamp](https://github.com/DataTalksClub/llm-zoomcamp) | Retrieval bake-off, then multi-tenant RAG | Recall@5/10 and MRR@10 for 4 search methods on 50+ questions; 0 cross-customer results across 30 adversarial queries |
| 4 | Agents and MCP | 5 | [Anthropic: Building effective agents](https://www.anthropic.com/engineering/building-effective-agents), [MCP for Beginners](https://github.com/microsoft/mcp-for-beginners), [Intro to LangGraph](https://academy.langchain.com/courses/intro-to-langgraph) | Agent loop from scratch, then an MCP server, then a human-approval workflow | Loop passes 12 of 15 test cases; a killed worker resumes without repeating tool calls; the approved action runs exactly once |
| 5 | Evals | 3 | [Evals FAQ by Hamel Husain and Shreya Shankar](https://hamel.dev/blog/posts/evals-faq/), [Anthropic: evals for agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) | Test suite in CI, plus an LLM judge checked against your labels | 50+ cases fail CI on a deliberately worse prompt; on held-out data the judge's true-positive and true-negative rates against your labels are 0.85 or better |
| 6 | Observability | 2 | [Chip Huyen: Building a GenAI Platform](https://huyenchip.com/2024/07/25/genai-platform.html), [Langfuse Academy](https://langfuse.com/academy) | Trace dashboard and prompt versions | p50/p95 latency, time to first token and cost per request on a dashboard; roll back a prompt without redeploying |
| 7 | Cost and latency | 2 | [OpenAI latency guide](https://developers.openai.com/api/docs/guides/latency-optimization), provider caching docs, [RouteLLM](https://lmsys.org/blog/2024-07-01-routellm) | Caching before/after, then small-model-first routing | Routing reaches 95% of the big model's quality at 50% or less of its cost (or you document why not) |
| 8 | Deployment | 1.5 | [vercel/chatbot](https://github.com/vercel/chatbot), free tiers of Neon, Clerk, Inngest and Upstash | A $0 multi-tenant slice | A stranger can sign up and run a 5+ minute job; an over-budget customer gets a clear quota message; a rate-limited provider falls back to another model |
| 9 | AI system design | 2 + parallel | [Hello Interview](https://www.hellointerview.com/learn/system-design/in-a-hurry/introduction), [system-design-primer](https://github.com/donnemartin/system-design-primer), [applied-llms.org](https://applied-llms.org/), [Evidently AI case studies](https://www.evidentlyai.com/ml-system-design) | Design doc, then reverse-engineer a published case study | An 11-section design doc with cost math; every part of the case study mapped to a building block |

Each stage in [ROADMAP.md](ROADMAP.md) has the full ordered list of free resources, what to skip, and paid courses with their free alternatives.

---

## The capstone: a security-questionnaire copilot

B2B software companies get security questionnaires and RFPs as spreadsheets with hundreds of questions. In this app a company uploads one, gets draft answers with citations from its own policy documents, and a person reviews only the uncertain answers before exporting.

It uses every stage without forcing it in:

- **RAG** over each customer's documents, with isolation between customers proven by a test
- **A durable workflow** where uncertain rows pause for human approval
- **An MCP server** so a customer's own agents can query approved answers
- **An eval suite in CI** that blocks a pull request that makes answers worse
- **Traces** showing cost per questionnaire and latency per step
- **Caching and small-model-first routing**, measured before and after
- **A real deployment** on free tiers, with sign-up, quotas and fallbacks

```mermaid
flowchart TB
  UI["Next.js UI<br/>upload, review queue, export"] --> API["Route handlers on Vercel<br/>Clerk orgs = customers, Upstash rate limits"]
  API --> JOBS["Durable jobs (Inngest)<br/>ingest documents, answer each row"]
  JOBS --> PIPE["Answer pipeline<br/>rewrite, hybrid search, rerank, cite"]
  PIPE --> DB[("Neon Postgres + pgvector<br/>row-level security per customer")]
  PIPE --> GW["Cloudflare AI Gateway<br/>small model first, fallback"]
  JOBS --> HUMAN["Human review<br/>uncertain rows pause"]
  HUMAN --> LIB["Approved answers<br/>reused as cache and as new test cases"]
  MCP["MCP server<br/>read-only, per-customer keys"] --> PIPE
  PIPE -.-> OBS["Langfuse traces<br/>cost, latency, scores"]
  CI["GitHub Actions<br/>eval gate on every PR"] -.-> PIPE
```

**Why this, and not another PDF chatbot:** the output is a reviewed work product, not a conversation. Isolation between customers is proven by a test that fails if someone breaks it. The eval results and cost per questionnaire are published in the README. Late-2026 job posts on Hacker News ask for LLM features shipped to production, "not just demos".

The 8-week build plan, eval gates, cost targets and the design doc it ships with are in [ROADMAP.md](ROADMAP.md#capstone-a-multi-tenant-security-questionnaire-copilot).

---

## Track your progress

Fork this repo and tick the boxes as you go.

- [ ] Stage 0: provider switchboard works on 4 providers
- [ ] Stage 1: sampling lab and model-comparison note
- [ ] Stage 2: typed JSON extractor with a 20-case eval, deployed
- [ ] Stage 3: retrieval bake-off table and a multi-tenant isolation test
- [ ] Stage 4: agent loop, MCP server and human-approval workflow
- [ ] Stage 5: eval suite gating CI, plus a judge checked against your labels
- [ ] Stage 6: trace dashboard and prompt rollback
- [ ] Stage 7: caching and routing, measured before and after
- [ ] Stage 8: $0 multi-tenant deployment with quotas and fallback
- [ ] Stage 9: design doc and case-study teardown
- [ ] Capstone: deployed, with a public eval table, and used by real people

---

## What practitioners say

- **Essential:** evals and error analysis, context engineering, tool design, retrieval quality, and plain good testing.
- **Optional for app builders:** training models from scratch and deep math. This is contested, but most say a foundation model plus good engineering is the job.
- **Overrated:** heavy frameworks before you understand the loop, and multi-agent designs by default. One multi-agent system Anthropic describes used about 15 times the tokens of a chat.
- **Python or TypeScript:** there is no consensus. Build product code in TypeScript and read Python, since most courses and eval tools are Python-first.
- **Finding good talks:** [HackerTube](https://karpathy.bearblog.dev/hacker-tube/) by Andrej Karpathy indexes YouTube videos recommended in Hacker News comments.

## Changed recently: check before you follow an old tutorial

- **GitHub Models was retired** on July 30, 2026, so tutorials that use it as a free model endpoint no longer work.
- **The MCP spec changed** on July 28, 2026. Tutorials made before then teach outdated setup; Microsoft's MCP for Beginners targets the new spec.
- **The `anthropics/courses` repo was archived** on September 15, 2026. Anthropic Academy replaces it.
- **Hugging Face's free inference credits are gone**, and Gradio and Docker Spaces need a paid plan apart from a small free GPU allowance.
- **Gemini's free tier uses your content** to improve Google's products. Send it made-up data only.

The full table of changes is in [ROADMAP.md](ROADMAP.md#changed-in-2025-2026-tutorials-and-free-tiers-that-now-break).

---

## How this was researched

Compiled with AI-assisted research in December 2026 from course pages, official docs, pricing pages and Hacker News, with point counts taken from the HN Algolia API. Reddit could not be accessed during research, so any Reddit opinion in the roadmap is secondhand. Items marked "unverified" in [ROADMAP.md](ROADMAP.md) were not confirmed against a primary source.

## Contributing

Found a dead link, a changed free tier, or a better free resource? Open an issue or a pull request. Everything recommended here must stay free to use.

## License

[CC BY 4.0](LICENSE): you can share and adapt this roadmap for any purpose, as long as you give credit.
