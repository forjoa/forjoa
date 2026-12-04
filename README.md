# Hi, I'm Joaquín 👋

**AI Software Engineer** based in Madrid. I build LLM-powered products end to end: agents with tool calling,
retrieval over knowledge bases, conversational flows wired to real business systems, and the web and mobile
apps people use them through.

- 🤖 Day to day: production conversational AI — agent orchestration, tool calling against internal APIs, embeddings and knowledge retrieval, multi-provider LLM routing.
- 📱 On the side: React Native / Expo apps and full-stack TypeScript.
- 🧪 What I care about: agents that are testable, observable and cheap to run, not just impressive in a demo.

🌐 Portfolio: **[joaquin-trujillo-portfolio.vercel.app](https://joaquin-trujillo-portfolio.vercel.app/)**

## Try it live

| Demo | What you can do |
| --- | --- |
| [**LLM toolkit playground**](https://llm-toolkit-playground.vercel.app) | Poke at 8 of the libraries below in your browser: injection guard, JSON repair, context trimming, smooth streaming, retries & circuit breakers, evals |
| [**Grounded**](https://grounded-citations.vercel.app) | Drop in your own Markdown/text docs and get cited answers; hybrid retrieval and its evals run client-side |
| [**Pocket Agent**](https://pocket-agent-demo.vercel.app) | The Expo app on the web, talking to its tool-calling agent API |

Demos that call a model use free models through OpenRouter: bring your own free key, it stays in your browser.
Uptime of everything deployed: [demo-status](https://github.com/forjoa/demo-status) (checked every 6 hours).

## Featured work

| Project | What it is | Stack |
| --- | --- | --- |
| [**pocket-agent**](https://github.com/forjoa/pocket-agent) · [live](https://pocket-agent-demo.vercel.app) | React Native chat app on a streaming, tool-calling agent (Claude, or free models via OpenRouter). Tools can run on the server or on the phone (location, battery) through a signed pause/resume protocol; multiple chats, Markdown, auth + rate limiting. | Expo · RN · Hono · Claude API |
| [**grounded**](https://github.com/forjoa/grounded) · [live](https://grounded-citations.vercel.app) | Cited answers over your docs: hybrid retrieval (BM25 + embeddings, RRF), optional LLM query expansion, Claude citations and a retrieval eval harness in CI. | TypeScript · RAG · evals |
| [**learn-loop-app**](https://github.com/forjoa/learn-loop-app) · [web](https://learn-loop-platform.vercel.app) · [api](https://github.com/forjoa/learn-loop-backend) | Learning platform: topics, live chat and AI-generated practice exams (cached per topic, rate limited). | Expo · RN · React · Express · Gemini |
| [**strata**](https://github.com/forjoa/strata) | Engineering-first baseline for AI-assisted projects. | Claude Code · conventions |
| [**intelligent-document-processing**](https://github.com/forjoa/intelligent-document-processing) · [live](https://intelligent-document-processing-eosin.vercel.app) | Send an invoice, get structured data back. | Python · LLMs |
| [**chatbots**](https://github.com/forjoa/chatbots) · [live](https://chatbots-lemon.vercel.app) | AI receptionist demos (clinic and restaurant) showing exactly what the bot knows. | TypeScript · LLMs |
| [**spendly**](https://github.com/forjoa/spendly) | SaaS to automate expense tracking. | Next.js · TypeScript |
| [**dataforge**](https://github.com/forjoa/dataforge) · [live](https://dataforge-beta.vercel.app) | pandas and SQL exercises on real datasets: code runs in the browser (Pyodide + SQLite), tasks graded automatically. | TypeScript |

## Open source toolkit for production LLM apps

| Library | What it solves |
| --- | --- |
| [**mcp-notes**](https://github.com/forjoa/mcp-notes) | MCP server: a persistent, searchable notebook for AI assistants, tested through a real MCP client |
| [**prompt-guard**](https://github.com/forjoa/prompt-guard) | Prompt-injection defenses: explainable detection rules + spotlighting of untrusted tool output |
| [**llm-eval-kit**](https://github.com/forjoa/llm-eval-kit) | Graders, LLM-as-judge, p50/p95 and case-level regression reports against a baseline |
| [**llm-resilience**](https://github.com/forjoa/llm-resilience) | Jittered backoff with Retry-After, circuit breakers, model fallback chains |
| [**llm-json**](https://github.com/forjoa/llm-json) | Extract, repair and validate JSON from model output, with self-correcting retries |
| [**agent-tools**](https://github.com/forjoa/agent-tools) | Define tools once with zod: API JSON Schema + parallel executor with timeouts and model-readable errors |
| [**stream-lines**](https://github.com/forjoa/stream-lines) | NDJSON and SSE parsing for fetch streams in Node, browsers and React Native |
| [**rn-offline-queue**](https://github.com/forjoa/rn-offline-queue) | Persistent offline queue for React Native with backoff and idempotency keys |
| [**convo-trim**](https://github.com/forjoa/convo-trim) | Token-budget trimming that never splits a tool_use from its tool_result |
| [**use-streaming-text**](https://github.com/forjoa/use-streaming-text) | React / React Native hook for a smooth, adaptive reveal of streamed tokens |

All typed, tested and with CI. Install any of them with `npm i github:forjoa/<name>`, or try them in the [playground](https://llm-toolkit-playground.vercel.app).

## Stack

**AI:** LLM agents & tool calling · RAG / embeddings · MCP · Claude, GPT and Gemini APIs · LiteLLM · evals  
**Mobile & web:** React Native · Expo · React · Next.js · Tailwind  
**Backend:** Node.js · TypeScript · Hono / Express · Redis · PostgreSQL · Supabase  
**Tooling:** GitHub Actions · Vitest / Jest · Claude Code

<p>
  <img src="https://skillicons.dev/icons?i=ts,react,nextjs,nodejs,redis,postgres,supabase,tailwind,python,githubactions&theme=dark" alt="Tech stack" />
</p>

## Contact

Open to talk about AI products and React Native — reach me through the [portfolio](https://joaquin-trujillo-portfolio.vercel.app/) or [LinkedIn](https://www.linkedin.com/in/joaquin-trujillo-851547254/).
