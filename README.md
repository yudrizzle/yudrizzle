<div align="center">

<img src="https://cdn.jsdelivr.net/gh/yu-fde/yu-fde@d92c6a408dc64000c69c7946a8006810f3d1757c/assets/banner.png" alt="Yu — Applied AI Engineer. Applied AI, engineered to ship." width="100%">

### Applied AI Engineer · LLM applications, agents & retrieval

I build the layer between a model and a product that people can actually rely on.

</div>

---

## About

I work on **applied AI**: the engineering that turns model capability into a dependable feature. That means agent integrations that stay inside their permissions, retrieval that shows its sources, and evaluations that catch a regression before a user does.

I do not train foundation models. I focus on the systems around them: tool boundaries, context assembly, deterministic checks, release gates, observability, and the last mile to a real workflow.

> **Prototype fast. Bound the risk. Measure the change.**

## What I build

| Area | The problem I like working on |
| --- | --- |
| **Agents & tool use** | Giving an assistant the smallest useful capability, with explicit boundaries and an auditable protocol |
| **Retrieval & grounding** | Returning context that is small, relevant, and traceable to the exact source lines |
| **Evaluation & release safety** | Replacing "it feels better" with reproducible checks, baseline comparisons, and CI gates |

## Selected work

| Project | What it is | Stack |
| --- | --- | --- |
| **[citeline](https://github.com/yu-fde/citeline)** | Inspectable Markdown retrieval for RAG: heading-aware chunks, BM25 ranking, exact line citations, and bounded context packs. | Python · BM25 · RAG |
| **[evaldesk](https://github.com/yu-fde/evaldesk)** | Deterministic regression harness for LLM features: golden cases, offline checks, Wilson interval, baseline gates, Markdown/JSON reports. | Python · Evals · CI |
| **[mcp-workspace-bridge](https://github.com/yu-fde/mcp-workspace-bridge)** | Read-only Model Context Protocol server that gives agents scoped access to a workspace. Zero dependencies, root-confined, tested over stdio. | Node.js · MCP · Agents |

Each project is intentionally small enough to audit, ships with tests, and runs without an API key. Start with the README; the architecture and trade-offs are written down, not hidden behind a demo.

## How I approach delivery

```text
01  Frame the workflow      Find the real task, the user, and the failure modes.
02  Prototype the loop      Choose the smallest capable model + retrieval + tool design.
03  Engineer for launch     Bound context and permissions. Add evals, observability, and rollback.
```

## Toolbox

<p>
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=node.js&logoColor=white">
  <img alt="MCP" src="https://img.shields.io/badge/MCP-tooling-38bdf8?style=flat-square">
  <img alt="RAG" src="https://img.shields.io/badge/RAG-retrieval-818cf8?style=flat-square">
  <img alt="AI Evals" src="https://img.shields.io/badge/AI-evaluation-a3e635?style=flat-square&logoColor=black">
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-CI-2088FF?style=flat-square&logo=githubactions&logoColor=white">
  <img alt="Git" src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white">
</p>

## Currently

- Building small, tested **applied-AI building blocks** in public.
- Exploring agent tool boundaries, grounded retrieval, and evaluation workflows that fit comfortably in CI.
- Open to conversations and collaboration around **AI applications, agents, RAG, and forward-deployed engineering**.

<div align="center">

_If a project is useful to you, open an issue with how you are using it — real workflow feedback makes the next iteration better._

</div>
