<p align="center">
  <img src="banner.svg" alt="Lucca Noronha Carvalho. Applied AI: LLM agents and document pipelines in production." width="100%">
</p>

I'm an applied AI engineer and founder, based in Luxembourg. With a small engineering team I build LLM agents and document pipelines that run in production, and the controls around them: evals before release, release guards in CI, structured outputs and human handoff.

Founder & CEO of [XMACNA](https://xmacna.ai) · Chief AI Officer of [Redigir](https://plataformaredigir.com.br)

## In production

**[Cobri](https://cobri.ai): health-plan quoting where the LLM never computes a price.**
The model talks to the user and calls tools; a deterministic engine owns every number. I architected the quoting engine (Node.js/TypeScript, PostgreSQL, Zod) and built the Python importer that reads carriers' PDF price tables with Claude Vision. Releases go through GitHub Actions CI and a daily end-to-end test against production.

**[XMACNA](https://xmacna.ai) agent platform: AI agents on WhatsApp for sales, support and back-office work.**
Architected with a small engineering team: n8n plus a TypeScript/Express server that generates, validates and rolls out workflows, with RAG on PostgreSQL/pgvector. Every conversation has an owner, and a human can take it over.

**[Redigir](https://plataformaredigir.com.br) automated essay grading, and its spin-off API [Corrigir.AI](https://corrigir.ai).**
I architected the grading system (vision OCR of handwriting, rubrics, LLMs from several vendors) and the evaluation practice behind it: outputs benchmarked against expert human graders, with explicit quality gates.

**Agent nodes for n8n (release candidate).**
Nodes that run Claude Agent SDK and Codex agents in an isolated executor, with JSON Schema output checks, capability allow-lists and content-free audit logs. I led their adversarial security review; every finding was fixed with a regression test.

## How I work

- **Evaluate before deploy.** Base and candidate versions of an agent are compared by an LLM judge and human labels before a change ships.
- **The model reads, code computes.** In Cobri the LLM handles the conversation and reads documents; a tested engine computes every price.
- **Guardrails are part of the product.** With my team: a fail-closed bot pause, a hardened tool contract for scheduling and an output filter.
- **Watch after release.** Every agent change ships with a watcher agent that reads production logs for a set period.

## Stack

| | |
|---|---|
| **LLM & agents** | tool calling, structured outputs (JSON Schema, Zod), RAG on PostgreSQL/pgvector, n8n, Claude Agent SDK, vision OCR |
| **Evals & security** | base-vs-candidate evals with LLM judge and human labels, agent regression tests, CI release guards, prompt-injection testing |
| **Engineering** | TypeScript/Node.js (Express), PostgreSQL, React, Directus, Docker, GitHub Actions, Jest; Python, FastAPI |
| **Cloud & models** | AWS (Elastic Beanstalk, RDS, S3, CloudFront, Bedrock), Azure OpenAI, OpenTelemetry/SigNoz; Anthropic Claude, OpenAI, Google Gemini |

## Find me

[LinkedIn](https://www.linkedin.com/in/lucca-noronha-carvalho) · [xmacna.ai](https://xmacna.ai) · [corrigir.ai](https://corrigir.ai) · [cobri.ai](https://cobri.ai)

Most of this code lives in private repositories. I'm glad to walk through any of these systems in depth.
